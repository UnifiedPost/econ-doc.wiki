## Release notes

### Release: 2024-01-16 | v1.1

Improvements after the audit

 - end-point **GET /Documents/standards**
   > description improved
 - end-point **GET /Documents/types**
   - added new document types: `MessageLevelResponse`, `InvoiceResponse` ⚠️
 - end-point **POST /Documents/send**
   >  description improved 
 - end-point **POST /Documents/search**
   - added new optional fields: `createdBetween`, `updatedBetween`
 - end-point **POST /Entities/search**
   - added new optional fields: `createdBetween`, `updatedBetween`
 - dar neištaisyta // fixed the responses by adding field `entityInfo.phoneNumber` (was missing in the previous release) ⚠️
    - end-point **POST /Entities/create**
    - end-point **GET /Entities/{id}**
    - end-point **PUT /Entities/{id}/edit**
    - end-point **PUT /Entities/{id}/secret-key**
    - end-point **POST /Entities/search**





### Release: 2023-11-06 | v1.0.1
 - end-point **POST /Authorization/token-create**
   - responses adjusted: 400, 401
 - end-point **GET /Authorization/token-refresh**
   - responses adjusted: 400, 401, 403
 - Enumerator **DocumentStatusEnum** enriched
   - [new, sent, `delivered`, received, error, held, deleted] ⚠️
 - end-point **GET /Documents/received-list** ⚠️
   - `POST` method changed into `GET`
 - end-point **POST /Documents/search**
   - request structure adjustments
 - end-point **GET /Entities/peppol-lookup/{id}**
   - responses adjusted: 200, 400
 - end-point **PUT /Entities/{id}/edit** ⚠️
   - `POST` method changed into `PUT`
   - request structure adjustments
 - end-point **POST /Entities/search**
   - request structure adjustments
 - end-point **GET /Entities/{id}**
   - response adjusted: 200
 - end-point **PUT /Entities/{id}/secret-key**
   - response adjusted: 200



### Release: 2023-10-13 | v1.0.0
 - initial version
