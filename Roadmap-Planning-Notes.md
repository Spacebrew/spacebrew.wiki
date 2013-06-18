## Session Discussion Topics - June 17, 2013  
  
### Milestones? Important key things to do?

I) Formalize and fully document Client API for release 1.0
* This will be a master API that will be used to base all language APIs off of. It should have base versions of function calls that will be clear, understandable, and regular for as many languages as possible.  
* One part of this will be deciding what our target platforms are, or some set of platforms that we at least want to keep in mind when we consider adding new types (i.e., Arduino Uno? Flash?).  
  * We should create comprehensive list and identify which ones we want to support for release 1.0 and which ones should be considered for future releases.
 
II) Formalize and fully document Server/Client Communication
* Identify if there are any additional features we want to add to the communication protocol for release 1.0
* Consider if we want to add any attributes to communication thinking about extendability for future

III) Ensure that all supported libraries match the previous two specs. Probably also create a test suite to test communication protocols as well as client APIs.

IV) Base types: how can we talk about 
a) reserved types (Vec2, Vec3, CvBlob, ?)
b) creating your own "known" type (e.g. I make apps that send "MyDopeType")
c) one-off types

V) High performance: what's the barrier to sending binary data or other high-performance stuff?

VI) Add federation
* What is meant by this?

VII) Formalize and fully document Server/Server Communication
* Do we have server/server communication? What do you have in mind here?

VIII) Refactor the server to some optimized language: Go, or C++, or Erlang, or Python
* "The idea generally is to make a standalone server as fast as possible."
* I think this should be a future release and not version 1.0. Definitely up for discussion (JT)


### Other major milestones to discuss:

A) Include an API for the Server, so it can be used directly in projects (this paired with Federation would allow for p2p comm.)

B) Include support for generic p2p communication bootstrapped by Spacebrew somehow. Examples where this can be useful is with setting up WebRTC communication, or using UDP broadcast.
 - Perhaps this is simply us making a few examples where we use Spacebrew to do this bootstrapping, then people can use those as "recipes" to migrate communication from Spacebrew to a more optimized comm. for their particular project. As experienced in our other events, we want the switch between communication systems to be as turn-key as possible.
 - On a side note: I believe the WebRTC consortium has a C++ library so we could ostensibly use WebRTC in C++ apps as well as the browser (and Python, Perl, etc. if we put together the hooks for the C++ library).