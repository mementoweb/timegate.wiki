### The Memento Framework

Resources on the web change over time. While many server keep archives of what these resources looked like in the past, it is often difficult for the user to retrieve the URI of such an archive for a specific point in time.

The [Memento Framework](http://www.mementoweb.org/) leverages the need for the user to do the search by hand. 

### Components

- Suppose a web resource is located at some URI. We call the resource the *Original Resource* and refer to its URI as the *URI-R*. This is the resource for which a user wants to find a prior version.
- A prior version of an Original Resource is called a *Memento* and we refer to its URI as the *URI-M*. There could be many Mementos for one Original Resource. Each having its own URI-Mi and each encapsulating the state of the Original Resource at a specific point in time.
- The TimeGate is the server which selects the best Memento of an Original Resource for a given datetime. This is where date time negotiation happens.

### 
