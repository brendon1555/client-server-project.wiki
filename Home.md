# Server

* Open socket

    `sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`
    
* Bind to socket

    `sock.bind(ip_address, port)`

* Listen on socket

    `sock.listen(1)`

* loop

    * Accept connection

        `conn, addr = sock.accept()`

    * Receive json data

        `data = conn.recv(4096)`

    * Unpack json

        `json_data = json.loads(data)`

    * Check received data against valid data

    * Send data

        `conn.sendall(data)`

* end loop

* Close connection

    `conn.close()`

# Client

* Open socket

    `sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)`

* Connect to server

    `sock.connect(ip_address, port)`

* loop

    * Send json data to server

        `sock.sendall(json_data)`

    * Receive response from server

        `result = sock.recv(4096)`

* end loop

* Close socket

    `sock.close()`


# json

* pack json

    `json.dumps(data)`

* unpack json

    `json.loads(json_data)`