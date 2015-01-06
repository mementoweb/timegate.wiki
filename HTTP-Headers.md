The Memento framework requires specific headers to work properly. Intuitively, a user needs to be able to know which server to contact 


Example
![Image](https://raw.githubusercontent.com/mementoweb/timegate/master/doc/uris_example.png)

* Add HTTP headers required by the Memento protocol to responses from the Original Resource and its Mementos:
  - For the Original Resource, add a "Link" header that points at its TimeGate
  - For each Memento, add a "Link" header that points at the TimeGate
  - For each Memento, add a "Link" header that points to the Original Resource
  - For each Memento, add a Memento-Datetime header that conveys the snapshot datetime

Using the previous example, and supposing a TimeGate server is running at `http://example.com/timegate/`, Memento HTTP response headers for the Original Resource and one Memento look as follows.
![Image](https://raw.githubusercontent.com/mementoweb/timegate/master/doc/headers_example.png)