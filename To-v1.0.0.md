Don't support Ruby <= 2.2
----

Use Ruby >= 2.3.


`BrickFTP::API` has removed
----

The `BrickFTP::API` is too much complex to maintenance. I wrote new `BrickFTP::RESTfulAPI` and remove `BrickFTP::API` to make maintenance easier.
The series of `BrickFTP::RESTfulAPI::{Command}#call(*args)` are mapped each BrickFTP's RESTful APIs.

See [`BrickFTP::RESTfulAPI`](https://github.com/koshigoe/brick_ftp/tree/97e36038563e4845a112bad8be452d46f4b7b745/lib/brick_ftp/restful_api) for more details.


Change signature of `BrickFTP::Client`
----

The `BrickFTP::Client` delegates to `BrickFTP::RESTfulAPI::{Command}#call(*args)`. Be careful, the method signature is changed.


Etc
---

- Remove CLI
- Remove Webhook
- Remove Configuration (`BrickFTP.configure`)
- Remove Cookie based authentication
- Remove some runtime dependencies
