# libamxb threat model

libamxb is the Ambiorix bus abstraction used by prplWare management
applications. Callers use it to connect to a bus, invoke methods, access
data-model objects and subscribe to events. Bus backends can pass arguments,
responses and notifications across process boundaries. The caller's access
depends on the selected backend and deployment policy.

The draft covers connection URI handling and the handling of data-model paths,
arguments, results and notifications at the library boundary. Bus-specific
transport and peer authorization are implemented in separate backend
repositories. The built shared library is under `/src/output`.
