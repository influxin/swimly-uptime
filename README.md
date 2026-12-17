# swimly-uptime

A five-minute probe of the Swimly API, kept in a public repository so it costs no Actions minutes.
It holds nothing but the workflow: no source code, no secrets, no credentials.

It calls `https://swim-platform-api.onrender.com/ready`, which runs a real query on the database.
A failed run is the alert.
