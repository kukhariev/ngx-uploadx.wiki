## Issue reporting 
### Copy request/response headers


  Right click individual requests to copy request/response headers. Also particularly useful, the `Copy as cURL` option will generate a curl query to reproduce the request. If the request type is _application/json_ you can also "replay" the request.

![copy_request_headers](https://user-images.githubusercontent.com/13515406/170861834-9b0996c7-ff7f-486c-a2d1-3d39b88ea3e9.gif)


***

### Formatting request/response headers block

Use triple backticks  ``` or triple backticks plus http to format request/response headers

````

  ```http
  POST http://example.com/upload
  Content-Type: application/json; charset=UTF-8
  X-Upload-Content-Length: 2469036
  X-Upload-Content-Type: video/mp4

  {"name":"file.mp4","mimeType":"video/mp4","size":2469036,"lastModified":1497077951924}
  ```
````
Result:

  ```http
  POST http://example.com/upload
  Content-Type: application/json; charset=UTF-8
  X-Upload-Content-Length: 2469036
  X-Upload-Content-Type: video/mp4

  {"name":"file.mp4","mimeType":"video/mp4","size":2469036,"lastModified":1497077951924}
  ```




