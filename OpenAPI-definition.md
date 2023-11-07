# Euroconnector OpenAPI definition

 - [Euroconnector OpenAPI definition](https://app.swaggerhub.com/apis-docs/euroconnector/econ-def){:target="_blank"}
 - [Product information (EN)](https://www.unifiedpostgroup.com/products/econnector)
 - [Product information (LT)](https://www.unifiedpostgroup.com/lt/products/econnector)


## Release notes

### Release: 2023-10-06 | v1.0.1
 - end-point `PUT /Entities/{id}/edit` ⚠️
   - `POST` method changed into `PUT`
   - request structure adjustments
 - end-point `POST /Authorization/token-create`
   - responses adjusted: 400, 401
 - end-point `GET /Authorization/token-refresh`
   - responses adjusted: 400, 401, 403
 - Enumerator `DocumentStatusEnum` enriched with the value `delivered`
 - end-point `/Documents/received-list` ⚠️
   - `POST` method changed into `GET`


### Release: 2023-10-13 | v1.0.0
 - initial version
