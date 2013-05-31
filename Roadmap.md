# Milestones? Important key things to do?

I) Formalize and fully document Client API
 - This will be a master API that will be used to base all language APIs off of. It should have base versions of function calls that will be clear, understandable, and regular for as many languages as possible.
 - One part of this will be deciding what our target platforms are, or some set of platforms that we at least want to keep in mind when we consider adding new types (i.e., Arduino Uno? Flash?)

II) Formalize and fully document Server/Client Communication

III) Ensure that all libraries we are providing match the previous two specs. Probably also create a test suite to test communication protocols as well as client APIs.

IV) Add federation

V) Formalize and fully document Server/Server Communication

VI) Refactor the server to some optimized language: Go, or C++, or Erlang, or Python
 - "The idea generally is to make a standalone server as fast as possible."


# Other major milestones to discuss:

A) Include an API for the Server, so it can be used directly in projects (this paired with Federation would allow for p2p comm.)

B) Include support for generic p2p communication bootstrapped by Spacebrew somehow. Examples where this can be useful is with setting up WebRTC communication, or using UDP broadcast.
 - Perhaps this is simply us making a few examples where we use Spacebrew to do this bootstrapping, then people can use those as "recipes" to migrate communication from Spacebrew to a more optimized comm. for their particular project. As experienced in our other events, we want the switch between communication systems to be as turn-key as possible.
 - On a side note: I believe the WebRTC consortium has a C++ library so we could ostensibly use WebRTC in C++ apps as well as the browser (and Python, Perl, etc. if we put together the hooks for the C++ library).