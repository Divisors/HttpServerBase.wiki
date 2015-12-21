This is a list of features that should be implemented in the final version; a spec, if you will. Items with a check mean that they've been completed AND merged into the main branch. A feature listed in **bold** indicates that it is a current priority. A '?' proceeding a feature means that it is being considered, and may not be put into the final product. A feature listed in _italics_ means that it is being deferred to a later (unspecified) version. A feature listed in a ~~strikethrough~~ indicates that it was considered, but will not be implemented.

- Http Server
  - [x] Connect to connections
    - [x] Wrap stream in `TcpChannel`
    - [ ] _DDoS filtering_
  - [x] Read from sockets
      - [x] `TcpChannel` read events work
  - [ ] Write to sockets
      - [ ] `TcpChannel` write events work
      - [ ] Data buffering
      - [ ] Some sort of writing multiple, small chunks of data at the same time