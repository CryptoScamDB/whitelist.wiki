# urls.yaml

## Structure
| Property | Required | Type | Description | Example Value |
| ------------- | :-----------: | :-----------: | :-----------: | :-----------: |
| `name` | :heavy_check_mark: | string | Name of company/project | `MyCrypto`
| `url`  | :heavy_check_mark:  | string | Full URL | `https://mycrypto.com`
| `featured`  | :x:  | boolean | Whether the entry should be featured [here](https://cryptoscamdb.org/verified) | `true`
| `description`  | :x:  | string | Description of entry | `Ethereum blockchain interface.`
| `addresses`  | :x:  | array | Addresses related to entry | `['0x4bbeEB066eD09B7AEd07bF39EEe0460DFa261520']`

## Example
```
-
    name: MyCrypto
    url: 'https://mycrypto.com'
    featured: true
    description: Ethereum blockchain interface.
    addresses:
      - '0x4bbeEB066eD09B7AEd07bF39EEe0460DFa261520'
```