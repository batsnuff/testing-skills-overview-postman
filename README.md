# API Testing with Postman 🔌

Postman collections demonstrating REST API testing: CRUD requests with `pm.test` assertions on status codes, response time and response body content.

## 📦 Collections

### 1. `Postman Collections/postman.json` — "Testowanie_REST"
CRUD operations on a `users` resource (ReqRes-style API):

| Request | Method | Assertions |
|---|---|---|
| Fetches all users | GET `{{baseUrl}}users` | status 200, response time < 200 ms |
| Create user | POST `{{baseUrl}}users` | status 200/201, response contains user name |
| Update user | PUT `{{baseUrl}}users/6` | status 200, response contains updated job |
| Update (patch) user | PATCH `{{baseUrl}}users/6` | — |
| Fetch single user | GET `{{baseUrl}}users/2` | status 200, Content-Type present |
| Register new user | POST `{{baseUrl}}register` | status 200 |
| Delete user | DELETE `{{baseUrl}}users/2` | status 204 |

### 2. `Postman Collections/postman_2.json` — "PokeAPI"
Read-only tests against the public [PokéAPI](https://pokeapi.co/):

| Request | Method | Assertions |
|---|---|---|
| Fetch Pokemon | GET `{{pokeUrl}}pokemon/pikachu/` | status 200, response contains Pokémon name |
| Fetch berry | GET `{{pokeUrl}}berry/cheri/` | status 200, response contains berry name |

## 🚀 How to run

1. Import a collection: Postman → **Import** → choose the `.json` file from `Postman Collections/`.
2. Import the environment: **Import** → `environments/local.postman_environment.json`, then select **"Local / Demo APIs"** in the environment picker (top right).
   - `baseUrl` → `https://reqres.in/api/` (demo REST API; swap for your own API base URL — keep the trailing slash, requests are built as `{{baseUrl}}users`)
   - `pokeUrl` → `https://pokeapi.co/api/v2/`
3. Open a request and hit **Send**, or run the whole collection with **Collection Runner** to execute all assertions at once.
4. Check the **Test Results** tab — every `pm.test(...)` assertion reports pass/fail.

## 🧪 What the assertions check

- **Status codes** — `pm.response.to.have.status(200)` (204 for DELETE)
- **Performance budget** — response time below 200 ms
- **Body content** — expected fields/values present in the JSON response
- **Headers** — `Content-Type` present on single-resource GET

## 🔭 Next steps

- [ ] Add negative tests (404 for missing user, 400 for invalid payload)
- [ ] Chain requests: save created user ID to a variable and reuse it in PUT/DELETE
- [ ] Run collections in CI with Newman + GitHub Actions
