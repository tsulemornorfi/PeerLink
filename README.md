# PeerLink

PeerLink is a study-partner discovery and coordination platform built for **NUS Orbital 2024**. It brings peer search, study-session planning, personal tasks and messaging into one web application.

## Features

- **Peer discovery:** create a profile and find other students by module, faculty/major and gender filters.
- **Study sessions:** browse sessions and create, edit or delete your own sessions with a date and location.
- **Personal tasks:** maintain a to-do list alongside your study plans.
- **Messaging:** STOMP/SockJS chat interface with conversation history stored in MongoDB.
- **Accounts:** register and sign in with password hashing, JWT issuance and token-validation endpoints.

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | React 18, TypeScript, Vite 5, Material UI, React Router |
| Backend | Java 17, Spring Boot 3.2.5, Spring Web, Spring Security |
| Data | MongoDB and Spring Data MongoDB |
| Messaging | Spring WebSocket, STOMP, SockJS, react-stomp-hooks |
| Authentication | JSON Web Tokens using JJWT |

The browser calls the backend through relative `/api/*` and `/auth` routes and connects to `/ws` for chat. Vite builds the frontend into Spring Boot's static-resource directory, so the application can be served from one origin.

## Repository structure

```text
src/main/client/peerlink/             React application and npm scripts
src/main/java/peerlink/peerlink/
  controllers/                       REST and messaging handlers
  services/                          Application logic
  db/model/                          MongoDB documents
  db/repository/                     MongoDB queries and repositories
  security/jwt/                      Token generation and validation
  config/                            HTTP security and WebSocket configuration
src/main/resources/
  application.properties             Backend configuration
  static/                            Generated frontend build (gitignored)
src/test/java/                       Spring application-context test
pom.xml                              Backend dependencies and build
```

## Run locally

### Prerequisites

- JDK 17, including `keytool`.
- Node.js 20 or later and npm.
- A MongoDB Atlas database user, cluster and network-access configuration.
- Internet access for dependency downloads and the NUSMods module list.

The steps below follow the repository's existing Atlas and HTTPS configuration. Run them from a local checkout:

```sh
git clone https://github.com/tsulemornorfi/PeerLink.git
cd PeerLink
```

### 1. Create local configuration

Generate a Base64 signing key:

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

Create `env.properties` in the repository root:

```properties
NAME=peerlink
PORT=8443
DB_USER=YOUR_ATLAS_DATABASE_USER
DB_PASSWORD=YOUR_URL_ENCODED_DATABASE_PASSWORD
DB_CLUSTER=YOUR_CLUSTER_HOST_WITHOUT_MONGODB_NET_SUFFIX
KEYSTORE_PATH=classpath:peerlink.p12
KEYSTORE_PASS=YOUR_LOCAL_KEYSTORE_PASSWORD
SECRET_KEY=YOUR_GENERATED_BASE64_SIGNING_KEY
```

For an Atlas hostname such as `cluster0.example.mongodb.net`, set `DB_CLUSTER=cluster0.example`: `application.properties` appends `.mongodb.net` itself. The database name is `peerlink`. Use the database user's credentials, rather than your Atlas website login, and URL-encode special characters in the password.

`env.properties` and the local keystore are gitignored. Keep your real credentials and signing key out of Git.

### 2. Create a local HTTPS certificate

From the repository root, run:

```sh
keytool -genkeypair -alias peerlink -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore src/main/resources/peerlink.p12 -validity 365 -ext "SAN=dns:localhost,ip:127.0.0.1"
```

Follow the prompts and use the same keystore password as `KEYSTORE_PASS`. The alias must match `NAME`. A self-signed certificate produces a browser trust warning during local development; use it only for your local instance.

### 3. Build the frontend

```sh
cd src/main/client/peerlink
npm ci
npm run build
cd ../../../..
```

The build writes to `src/main/resources/static/`. Install frontend dependencies in this directory, not the repository root.

### 4. Start Spring Boot

On macOS/Linux:

```sh
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Run the backend from the repository root so that `file:env.properties` resolves correctly. Open **https://localhost:8443/**, register an account and complete its profile. A second account in a separate browser profile is useful for trying peer discovery and messaging.

## Development and checks

Frontend scripts, run from `src/main/client/peerlink`:

```sh
npm run dev       # Vite development server
npm run build     # TypeScript check and production build
npm run lint      # ESLint
```

The checked-in Vite configuration has no backend proxy. For separate frontend/backend development, add proxy routes for `/api`, `/auth` and `/ws` (with WebSocket forwarding), and align the browser origin with `WebSocketConfig.java`. The existing explicit WebSocket origin is `http://localhost:3000`; Vite otherwise uses its own default port. The built frontend served by Spring Boot is the simpler starting point.

Backend checks, from the repository root:

```sh
./mvnw test
./mvnw package
```

On Windows, substitute `.\mvnw.cmd` for `./mvnw`. The existing test loads the Spring application context and needs the backend configuration and its external dependencies. Build the frontend before packaging if the JAR should include the UI; Maven does not invoke the frontend build automatically.

## Implementation notes

- This is an academic prototype. JWT checks exist in selected handlers, while the global HTTP security configuration currently permits all requests. Consistent endpoint authorisation remains work to complete before a public deployment.
- Module selection currently reads a fixed **2018–2019** NUSMods module list. Update the URLs in `Matching.tsx` and `ProfilePage.tsx` when using a different academic year.
