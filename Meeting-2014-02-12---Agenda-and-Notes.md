* call/response functionality
    - Josh was using the example of a set of clients which all need unique colors, they should be able to request a color from a central server (to avoid collisions), but you don't want the overhead of client A filtering out a response directed at client B. Think about the same problem, but with QR codes instead of colors.
    - new type? (looper? Service/Consumer? call(er)/response(responder)?)
    - general support for HTTP/web services
        * does it have to be limited to many-to-one?
        * are there other pre-existing examples for how this might work besides HTTP?
            - oracle?
    - difference between publisher and service?
        * Perhaps these connections are bidirectional in that they can have incoming and outgoing data, but follow an HTTP model where the caller sends a request and the responder replies with a response.
* server monitoring
    - providing hooks for existing services
        * "Pager Duty"
    - if dies, restart & e-mail, if restart fails, e-mail and stop
* automated deployment (building aws image/whatever vm)
    - Vagrant VM?
    - Docker?
* non-coding-centric student work
    - AR: think about tasks that students without extensive interest/background in programming can do to contribute to the Spacebrew project.
        * respond to Julio
* complex (tupled) types
    - maybe not tupled simple types, but separatable complex types
        * AR: quin to draw out how connecting simple types to complex types would work

####Didn't discuss:
* binary data
    - A branch should be started where this can begin
* message-size concerns
    - Are there guiding principles that should be considered when contemplating adding overhead to the message structure?
* short messages
    - An opt-in approach
    - The server would send the minimum amount of JSON overhead to subscribers. (for example not sending the subscriber name if there is only one subscriber for the target client)
    - A branch could be started to show how this looks. It does complexify client libraries though... but not client API.
        * Since it is opt-in, the client library could ignore it completely and just never "opt-in"
    - Mostly this is proposed to make it easier to connect embedded devices to the system

============
####KEY
"AR" stands for "Action Required"