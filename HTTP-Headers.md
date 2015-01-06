The Memento framework requires specific HTTP headers in order to work properly. Those must be added in the server responses for Original Resources and Mementos.

Intuitively, a user needs to be able to know which server to contact to do the time negotiation. Hence a link to the TimeGate is needed from both the Original Resource and the Mementos. Additionally, a Memento advertise itself as such by providing the date time the snapshot was taken, and a link to the Original Resource.

Let's take the following example: Suppose a server is handling requests for the following URIs.
![Image](https://raw.githubusercontent.com/mementoweb/timegate/master/doc/uris_example.png)

* Each time a server responds to requests for any of these URIs, standards HTTP headers are returned. With Memento, the following headers are added:
  - For the Original Resource, add a "Link" header that points at its TimeGate
  - For each Memento, add a "Link" header that points at the TimeGate
  - For each Memento, add a "Link" header that points to the Original Resource
  - For each Memento, add a Memento-Datetime header that conveys the snapshot datetime

Using the previous example, and supposing a TimeGate server is running at `http://example.com/timegate/`, Memento HTTP response headers for the Original Resource and one Memento look as follows.
![Image](https://raw.githubusercontent.com/mementoweb/timegate/master/doc/headers_example.png)