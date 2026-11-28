# UPI Without Internet

A Spring Boot demo backend that shows how a UPI-style payment could travel **through an offline Bluetooth mesh** of phones and be settled safely once any one of them reaches the internet.

The sender's phone has no connectivity. It encrypts a payment instruction, hands it to nearby phones, and those phones gossip it onward. As soon as a phone with 4G (a *bridge node*) holds the packet, it uploads it to the backend, which decrypts, de-duplicates and settles it. The mesh is simulated in-process, so the whole demo runs with zero setup.

**🔗 Live demo: https://upi-offline-mesh-236z.onrender.com/**

> Hosted on Render's free tier, so the first request after a period of inactivity may take up to a minute while the service wakes up. Data is in-memory and resets whenever the service restarts.

---

## How it works

```
 Sender (offline)           Offline phones              Bridge node (has 4G)         Backend
 ───────────────           ──────────────              ────────────────────         ───────
 build instruction  ──►   gossip, TTL-- per hop  ──►   POST /api/bridge/ingest ──►  hash → dedupe
 encrypt (RSA+AES)                                                                   decrypt → verify
                                                                                     freshness → settle
```

1. **Create** – the sender builds a `PaymentInstruction` (sender VPA, receiver VPA, amount, hashed PIN, random nonce, `signedAt`) and encrypts it with the server's public key.
2. **Gossip** – the encrypted `MeshPacket` (packet id, TTL, ciphertext) is copied between devices; TTL drops by one per hop.
3. **Upload** – any device with internet POSTs the packet to `/api/bridge/ingest`.
4. **Ingest** – the server runs this pipeline:
   1. SHA-256 hash of the ciphertext
   2. **Idempotency claim**: only the first copy proceeds, the rest are `DUPLICATE_DROPPED`
   3. Hybrid decrypt: tampered or junk packets are `INVALID`
   4. **Freshness check** against `signedAt` (replay protection)
   5. **Settlement**: atomic debit and credit in one DB transaction

## Security & correctness design

| Concern | How it's handled |
|---|---|
| Untrusted phones carry the packet | Hybrid encryption: RSA-2048 OAEP-SHA256 wraps a per-packet AES-256 key; payload is AES-GCM. Intermediates see only ciphertext. |
| Tampering | AES-GCM authentication tag, so any modified bit fails decryption (`INVALID`). |
| Same packet via several bridges at once | `IdempotencyService.claim()` uses an atomic `putIfAbsent`, so exactly one caller wins (the in-memory equivalent of Redis `SETNX`). |
| Replay of old packets | `signedAt` must be within `packet-max-age-seconds`; future-dated packets (beyond 5 min skew) are rejected. |
| Concurrent updates to one account | `@Transactional` settlement plus JPA optimistic locking (`@Version`), with up to 3 retries and then `retry_later`. |
| Insufficient funds | Recorded as a `REJECTED` transaction; no balances change. |

Wire format of the ciphertext (Base64): `[256 B RSA-encrypted AES key][12 B GCM IV][ciphertext + 16 B tag]`

## Tech stack

- Java 17, Spring Boot 3.3.5 (Web, Thymeleaf, Data JPA, Validation)
- H2 in-memory database (recreated on each start)
- Maven (wrapper included), JUnit 5
- Docker multi-stage build, GitHub Actions CI

## Getting started

### Try it online

Open the [live demo](https://upi-offline-mesh-236z.onrender.com/) and follow the steps in [Try the demo](#try-the-demo). You can also call the API directly, e.g. `curl https://upi-offline-mesh-236z.onrender.com/api/accounts`.

### Prerequisites
- JDK 17+ (Maven is not required; the wrapper is included)

### Run

```bash
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

Open **http://localhost:8080** for the interactive dashboard. Set `PORT` to change the port.

### Test

```bash
./mvnw test
```

### Docker

```bash
docker build -t upi-offline-mesh .
docker run -p 8080:8080 upi-offline-mesh
```

The image caps the JVM at `-Xmx350m` so it fits a 512 MB free-tier instance.

## Try the demo

The app seeds four accounts and five virtual phones.

| Account | Starting balance |
|---|---|
| `alice@demo` | ₹5000.00 |
| `bob@demo` | ₹1000.00 |
| `carol@demo` | ₹2500.00 |
| `dave@demo` | ₹500.00 |

Devices: `phone-alice`, `phone-stranger1`, `phone-stranger2`, `phone-stranger3` (all offline) and `phone-bridge` (has internet).

On the dashboard:

1. **Send** a payment from Alice to Bob. It lands only on `phone-alice`.
2. Click **Gossip** (once or more). The packet spreads to every phone, including the bridge.
3. Click **Flush**. Bridge nodes upload in parallel. Exactly one upload settles and the others are dropped as duplicates.
4. Watch balances and the transaction list update. **Reset** clears the mesh and idempotency cache.

## REST API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/server-key` | Server public key and scheme description |
| `POST` | `/api/demo/send` | Build and encrypt a packet server-side and inject it into the mesh |
| `GET` | `/api/mesh/state` | Devices, held packets, idempotency cache size |
| `POST` | `/api/mesh/gossip` | Run one gossip round |
| `POST` | `/api/mesh/flush` | Bridge nodes upload everything they hold, in parallel |
| `POST` | `/api/mesh/reset` | Clear mesh and idempotency cache |
| `POST` | `/api/bridge/ingest` | **The production endpoint** a real bridge app would call |
| `GET` | `/api/accounts` | List accounts and balances |
| `GET` | `/api/transactions` | 20 most recent transactions |

Example:

```bash
curl -X POST localhost:8080/api/demo/send \
  -H 'Content-Type: application/json' \
  -d '{"senderVpa":"alice@demo","receiverVpa":"bob@demo","amount":100,"pin":"1234","ttl":5}'

curl -X POST localhost:8080/api/mesh/gossip
curl -X POST localhost:8080/api/mesh/flush
```

`/api/bridge/ingest` accepts a `MeshPacket` JSON body plus optional headers `X-Bridge-Node-Id` and `X-Hop-Count`, and returns one of `SETTLED`, `DUPLICATE_DROPPED` or `INVALID`.

## Configuration

`src/main/resources/application.properties`

| Property | Default | Description |
|---|---|---|
| `server.port` | `${PORT:8080}` | HTTP port |
| `upi.mesh.idempotency-ttl-seconds` | `86400` | How long a packet hash is remembered |
| `upi.mesh.packet-max-age-seconds` | `86400` | Max packet age before it's rejected as stale |
| `spring.h2.console.enabled` | `false` | Enable the H2 console at `/h2-console` |

## Tests

`IdempotencyConcurrencyTest` covers:

- **Triple delivery**: one packet uploaded by three bridges at the same instant settles exactly once, and balances move exactly once.
- **Tamper detection**: a flipped ciphertext byte is rejected as `INVALID`.
- **Crypto round-trip**: encrypt then decrypt preserves the payment instruction.

## Project structure

```
src/main/java/com/demo/upimesh/
├── UpiMeshApplication.java
├── config/        AppConfig
├── controller/    ApiController (REST), DashboardController (UI)
├── crypto/        HybridCryptoService, ServerKeyHolder
├── model/         Account, Transaction, MeshPacket, PaymentInstruction + repositories
└── service/       BridgeIngestionService, IdempotencyService, SettlementService,
                   MeshSimulatorService, VirtualDevice, DemoService
src/main/resources/templates/dashboard.html
src/test/java/com/demo/upimesh/IdempotencyConcurrencyTest.java
```

## Limitations (demo scope)

- The Bluetooth mesh is **simulated**; there is no real BLE or Android client.
- A fresh RSA keypair is generated on every startup, so packets don't survive a restart. Production would use a managed key (KMS/HSM).
- The idempotency cache is in-memory and single-instance. Use Redis (`SETNX` + TTL) when running multiple instances.
- The PIN hash is carried in the payload but is not verified server-side, and there is no sender signature or authentication on `/api/bridge/ingest`.
- H2 data is lost on shutdown.

## License

No license specified. Add one before publishing.
