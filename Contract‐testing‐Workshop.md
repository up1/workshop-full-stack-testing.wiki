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
        "Content-Type": "application/json",
      },
      body: {
        blogCount: like(1),
        body: eachLike({
          id: like(1),
          title: like("Mock Blog 1"),
          description: like("Description of blog 1"),
          tags: eachLike("tag 1"),
          username: like("Somkiat Pui"),
          createdDate: like("2024/05/02"),
          favoritesCount: like(100),
        }),
      },
    },
  });

  await provider.executeTest(async (mockService) => {
    const products = await productGateway.callGetAllProducts(
      mockService.url,
      "mock token"
    );
    expect(products.blogCount).toEqual(1);
    // Check json schema
    expect(products.body[0]).toEqual({
      id: expect.any(Number),
      title: expect.any(String),
      description: expect.any(String),
      tags: expect.any(Array),
      username: expect.any(String),
      createdDate: expect.any(String),
      favoritesCount: expect.any(Number),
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

## 4. Producer = Product service => Verify from contract file

## 4.1 with code in `product-service`

Install dependencies
```
$cd product-service
$npm i -D @pact-foundation/pact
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
$npm run test:contract
```

### 4.2 with Pact CLI
```
$pact-provider-verifier --provider-base-url http://localhost:3002 --pact-broker-base-url http://178.128.27.230:9292 --broker-username pact_workshop --broker-password pact_workshop --provider product-service --wait 10 --publish-verification-results true --provider-app-version 1.0.0 --wait 10 
```

### 4.3 with Docker
```
$docker compose -f docker-compose-pact.yml up pact_broker_verify --remove-orphans
```
