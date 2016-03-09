## TCP Server

Check out the [TCP Server Documentation](https://github.com/noppoMan/Suv/wiki/Server#tcpserver)


### TCP Client

```swift
let client = TCP()
client.connect(Address(host: "127.0.0.1", port: 3000)) { res in
    if case .Success = res {
        client.write(Buffer("ping"))

        client.read { res in
            if case .Data(let buf) = res {
                print(buf.toString()!) // => pong
            }
        }

        client.shutdown() // close connection
        client.close() // close stream handle
    }
}
```