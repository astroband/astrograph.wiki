### ✔️ Supported

- Get operations for account
  <details><summary>Example</summary>
  
  ```graphql
  query($id: AccountID!) {
    account(id: $id) {
      id
      operations(last: 10) {
        nodes {
          id
          kind
          dateTime
        }
      }
    }
  }
  ```
  </details>
  
  <details><summary>Example (with payment details)</summary>
  
  ```graphql
  query($id: AccountID!) {
    account(id: $id) {
      id
      operations(last: 10) {
        pageInfo {
          startCursor
          endCursor
        }
        nodes {
          id
          kind
          dateTime
          ... on PaymentOperation {
            sourceAccount {
              id
            }
            destination {
              id
            }
            asset {
              code
              issuer {
                id
              }
            }
            amount
          }
        }
      }
    }
  }
  ```
  </details>

- Get top 10 holders for account ([#155](/astroband/astrograph/pull/155))
  <details><summary>Example</summary>

  ```graphql
  query($asset: AssetID!) {
    asset(id: $asset) {
      code
      issuer {
        id
      }
      balances(last: 10) {
        nodes {
          account {
            id
          }
          balance
        }
      }
    }
  }
  ```
  </details>

- Filter accounts by data entry key/value ([#164](/astroband/astrograph/pull/164))
  <details><summary>Example</summary>

  ```graphql
  query {
    accounts(
      data: {
        name: "foo",
        value: "bar"
      },
      first: 5
    ) {   
      nodes {
        id
      }
    }
  }
  ```
  </details>

- Get assets issued by the account ([#159](/astroband/astrograph/pull/159))
  <details><summary>Example</summary>

  ```graphql
    {
      account(id: "GBSTRUSD7IRX73RQZBL3RQUH6KS3O4NYFY3QCALDLZD77XMZOPWAVTUK") {
        assets(first: 5) {
          nodes {
            code
            holdersCount
            unauthorizedHoldersCount
            totalSupply
            authRequired
          }
        }
      }
    }
  ```
  </details>
### 🕦 In orbit

- Filter transactions by memo ([#97](/astroband/astrograph/issues/97))