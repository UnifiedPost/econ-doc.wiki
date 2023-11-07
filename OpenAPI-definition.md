# Euroconnector OpenAPI definition

 - [Euroconnector OpenAPI definition](https://app.swaggerhub.com/apis-docs/euroconnector/econ-def){:target="_blank"}
 - [Product information (EN)](https://www.unifiedpostgroup.com/products/econnector)
 - [Product information (LT)](https://www.unifiedpostgroup.com/lt/products/econnector)


## Release notes

### Release: 2023-10-06 | v1.0.1
 - end-point `POST /Authorization/token-create`
   - responses adjusted: 400, 401
 - end-point `GET /Authorization/token-refresh`
   - responses adjusted: 400, 401, 403
 - Document status enumerator `DocumentStatusEnum` enriched
   - enum: [new, sent, **delivered**, received, error, held, deleted]
 - end-point `GET /Documents/received-list` ⚠️
   - `POST` method changed into `GET`
 - end-point `POST /Documents/search`
   - request structure adjustments
 - end-point `GET /Entities/peppol-lookup/{id}`
   - responses adjusted: 200, 400
 - end-point `PUT /Entities/{id}/edit` ⚠️
   - `POST` method changed into `PUT`
   - request structure adjustments
 - end-point `POST /Entities/search`
   - request structure adjustments
 - end-point `GET /Entities/{id}`
   - response adjusted: 200
 - end-point `PUT /Entities/{id}/secret-key`
   - response adjusted: 200



### Release: 2023-10-13 | v1.0.0
 - initial version
