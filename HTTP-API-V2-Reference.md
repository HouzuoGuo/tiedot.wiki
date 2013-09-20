## General info

API requests may use any of GET/PUT/POST methods to pass parameter values.

Server response always contains `Cache-Control: must-revalidate` header. Most responses use `applicaton/json` content type, but there are exceptions.

The V2 API is more efficient and simpler compare to V1 API.

## Generic error response

Server returns HTTP status 400 when:

- API required parameter does not have a value (e.g. ID is required but not given).
- Parameter does not contain correct value data type (e.g. ID should be a number, but letter S is given).
- It is not possible to fullfill the request (e.g. inserting a new document tht is not JSON).

When internal error occurs, server will log a message and return HTTP status 500.

HTTP 4xx/5xx response will alway include a text message (__not JSON__) to help with diagnostics.

## Collection management

<table>
  <tr>
    <th>Function</th>
    <th>URL</th>
    <th>Parameters</th>
    <th>Normal response</th>
  </tr>
  <tr>
    <td>Create a collection</td>
    <td>/create</td>
    <td>Collection name `col`</td>
    <td>HTTP 201</td>
  </tr>
  <tr>
    <td>Get all collection names</td>
    <td>/all</td>
    <td></td>
    <td>HTTP 200 and a JSON array of all collection names</td>
  </tr>
  <tr>
    <td>Rename a collection</td>
    <td>/rename</td>
    <td>Original name `old` and new name `new`</td>
    <td>HTTP 200</td>
  </tr>
  <tr>
    <td>Drop a collection</td>
    <td>/drop</td>
    <td>Collection name `col`</td>
    <td>HTTP 200</td>
  </tr>
  <tr>
    <td>Scrub collection</td>
    <td>/scrub</td>
    <td>Collection name `col`</td>
    <td>HTTP 200</td>
  </tr>
</table>

## Query endpoints

Query endpoints return content type `text/plan` instead of JSON.

<table>
  <tr>
    <th>Function</th>
    <th>URL</th>
    <th>Parameters</th>
    <th>Normal response</th>
  </tr>
  <tr>
    <td>Get document conents</td>
    <td>/query</td>
    <td>Collection `col` and query string `q`</td>
    <td>HTTP 200 and result documents (one per line)</td>
  </tr>
  <tr>
    <td>Get document IDs</td>
    <td>/queryID</td>
    <td>Collection `col` and query string `q`</td>
    <td>HTTP 200 and result docment IDs (one per line)</td>
  </tr>
  <tr>
    <td>Count results</td>
    <td>/count</td>
    <td>Collection `col` and query string `q`</td>
    <td>HTTP 200 and an integer number</td>
  </tr>
</table>

## Document management

<table>
  <tr>
    <th>Function</th>
    <th>URL</th>
    <th>Parameters</th>
    <th>Normal response</th>
  </tr>
  <tr>
    <td>Insert a document</td>
    <td>/insert</td>
    <td>Collection name `col` and JSON document string `doc`</td>
    <td>HTTP 201<br/>(New document ID)</td>
  </tr>
  <tr>
    <td>Get a document</td>
    <td>/get</td>
    <td>col=(collection name)<br/>id=(document ID)</td>
    <td>HTTP 200<br/>(JSON document)</td>
  </tr>
  <tr>
    <td>Update a document</td>
    <td>/update</td>
    <td>col=(collection name)<br/>id=(document ID)<br/>doc=(JSON document)</td>
    <td>HTTP 200<br/>(New document ID, could be the same as original ID)</td>
  </tr>
  <tr>
    <td>Delete a document</td>
    <td>/delete</td>
    <td>col=(collection name)<br/>id=(document ID)</td>
    <td>HTTP 200</td>
  </tr>
</table>

## Index management endpoints

All the endpoints below are __synchronized__.

<table>
  <tr>
    <th>Function</th>
    <th>Endpoint</th>
    <th>Required parameters</th>
    <th>Normal response</th>
  </tr>
  <tr>
    <td>Create index</td>
    <td>/index</td>
    <td>col=(collection name)<br/>path=(path segments, joined by comma)</td>
    <td>HTTP 201</td>
  </tr>
  <tr>
    <td>List all index in a collection</td>
    <td>/indexes</td>
    <td>col=(collection name)</td>
    <td>HTTP 200<br/>(JSON array of indexed paths)</td>
  </tr>
  <tr>
    <td>Remove an index</td>
    <td>/unindex</td>
    <td>col=(collection name)<br/>path=(path segments, joined by comma)</td>
    <td>HTTP 200<br/></td>
  </tr>
</table>

## Miscelenous endpoints

All the endpoints below are __synchronized__.

<table>
  <tr>
    <th>Function</th>
    <th>Endpoint</th>
    <th>Required parameters</th>
    <th>Normal response</th>
  </tr>
  <tr>
    <td>Shutdown server</td>
    <td>/shutdown</td>
    <td>(nil)</td>
    <td>No response<br/>Connection closed</td>
  </tr>
</table>

[Version 2 API]: https://github.com/HouzuoGuo/tiedot/wiki/HTTP-API-V2-Reference