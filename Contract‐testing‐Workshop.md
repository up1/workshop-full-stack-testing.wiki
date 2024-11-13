# Contract testing workshop
* Pact
* NodeJS

## 1. Install pact in Auth-service
```
$cd auth-service
$npm i -D @pact-foundation/pact
```

## 2. Write tests in Auth-service
* Unit test
* Generate contract file from tests

File `contract-tests/product.contract.spec.js`
```
const productGateway = require("../../app/gateways/product.gateway");
const path = require("path");
const {
  PactV3,
  MatchersV3,
  SpecificationVersion,
} = require("@pact-foundation/pact");
const { like, eachLike } = MatchersV3;

const provider = new PactV3({
  consumer: "auth-service",
  provider: "product-service",
  log: path.resolve(process.cwd(), "logs", "pact.log"),
  logLevel: "warn",
  dir: path.resolve(process.cwd(), "pacts"),
  spec: SpecificationVersion.SPECIFICATION_VERSION_V2,
});

test("Success to get all products", async () => {
  // set up Pact interactions
  await provider.addInteraction({
    states: [{ description: "Valid JWT token" }],
    uponReceiving: "Get all products",
    withRequest: {
      method: "GET",
      path: "/api/products",
    },
    willRespondWith: {
      status: 200,
      headers: {
        "Content-Type": "application/json; charset=utf-8",
      },
      body: eachLike({
        id: like(1),
        name: like("product 1"),
        description: like("product 1 description"),
        price: like(100)
      }),
    },
  });

  await provider.executeTest(async (mockService) => {
    const products = await productGateway.callGetAllProducts(
      mockService.url,
      "mock token"
    );
    // Check json schema
    expect(products[0]).toEqual({
      id: expect.any(Number),
      name: expect.any(String),
      description: expect.any(String),
      price: expect.any(Number),
    });
  });
});
```

Edit file `package.json`
```
"scripts": {
    ...
    "contract-test": "jest --testPathPattern=__tests__/contract-tests/"
}

```

Run test
```
$npm run contract-test
```

Generate contract file in folder `/pacts/`

## 3. Consumer = Auth service => Publish contract file to Pact Broker

### 3.1 with [Pact CLI](https://github.com/pact-foundation/pact-ruby-standalone)

```
$pact-broker publish ./pacts --consumer-app-version 1.0 --broker-base-url http://178.128.27.230:9292 --broker-username pact_workshop --broker-password pact_workshop
```

### 3.2 with Docker
```
$docker compose -f docker-compose-pact.yml up pact_broker_publish --remove-orphans
```

## 4. Provider = Product service => Verify from contract file

### 4.1 with test in `product-service`

Install dependencies
```
$cd product-service
$npm i -D @pact-foundation/pact
```

Create test case in `__tests__/contract-tests/product.pact.spec.js`
```
const { Verifier } = require("@pact-foundation/pact");

const token = process.env.CONTRACT_TEST_AUTH_TOKEN;

describe("Pact Verification", () => {
  test("verifies the pact", async () => {
    const opts = {
      customProviderHeaders: [`x-access-token: ${token}`],
      provider: "product-service",
      providerBaseUrl: "http://localhost:3002",

      pactBrokerUrl: "http://178.128.27.230:9292",
      consumerVersionSelectors: ["1.0.0"],
      pactBrokerUsername: "pact_workshop",
      pactBrokerPassword: "pact_workshop",
      publishVerificationResult: true,
      providerVersion: "1.0.0",
      log: "INFO", // Set to "DEBUG" to see output
    };
    return new Verifier(opts).verifyProvider().then((output) => {
      console.log(output);
    });
  });
});
```

Edit file `package.json`
```
"scripts": {
    ...
    "contract-test": "jest --testPathPattern=__tests__/contract-tests/"
},
```

Run Pact verify
```
$export CONTRACT_TEST_AUTH_TOKEN=<access token>
$npm run contract-test
```
Result = failure !!

Start product service
```
$cd product-service
$node server.js

Server is running on port 3002.
```

Run test again ...


### 4.2 with Pact CLI
```
$export CONTRACT_TEST_AUTH_TOKEN=<access token>
$pact-provider-verifier --provider-base-url http://localhost:3002 --pact-broker-base-url http://178.128.27.230:9292 --broker-username pact_workshop --broker-password pact_workshop --provider product-service --wait 10 --publish-verification-results true --provider-app-version 1.0.0 --wait 10  --custom-provider-header="x-access-token: ${CONTRACT_TEST_AUTH_TOKEN}"
```

### 4.3 with Docker
```
$export CONTRACT_TEST_AUTH_TOKEN=<access token>
$docker compose -f docker-compose-pact.yml up pact_broker_verify --remove-orphans
```
