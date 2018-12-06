# urls.yaml

## Structure
| Property | Required | Type | Description | Example Value |
| ------------- | :-----------: | :-----------: | :-----------: | :-----------: |
| `name` | :heavy_check_mark: | string | Name of company/project | `MyCrypto`
| `url`  | :heavy_check_mark:  | string | Full URL | `https://mycrypto.com`
| `featured`  | :x:  | boolean | Whether the entry should be featured [here](https://cryptoscamdb.org/verified) | `true`
| `description`  | :x:  | string | Description of entry | `MyCrypto is a free, open-source interface for interacting with the blockchain`
| `email` | :x: | string | Support email | `support@mycrypto.com`
| `twitter` | :x: | string | Full URL to twitter account | `https://twitter.com/MyCrypto`
| `facebook` | :x: | string | Full URL to Facebook page | `https://www.facebook.com/mycryptoHQ/`
| `github` | :x: | string | Full URL to Github organization | `https://github.com/MyCryptoHQ`
| `medium` | :x: | string | Full URL to Medium blog | `https://medium.com/@MyCrypto`
| `linkedin` | :x: | string | Full URL to LinkedIn company | `https://www.linkedin.com/company/mycrypto/`
| `addresses`  | :x:  | array | Addresses related to entry | `['0x4bbeEB066eD09B7AEd07bF39EEe0460DFa261520']`

## Example
```
-
    name: MyCrypto
    url: 'https://mycrypto.com'
    featured: true
    description: MyCrypto is a free, open-source interface for interacting with the blockchain
    email: support@mycrypto.com
    twitter: https://twitter.com/MyCrypto
    facebook: https://www.facebook.com/mycryptoHQ/
    medium: https://medium.com/@MyCrypto
    linkedin: https://www.linkedin.com/company/mycrypto/
    addresses:
      - '0x4bbeEB066eD09B7AEd07bF39EEe0460DFa261520'
```