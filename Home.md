# UDP Latency

```mermaid
sequenceDiagram
    Client->>+HTTP Server: /authorize?access_token=<...>
    HTTP Server->>HTTP Server: Verify access_token
    HTTP Server-->>-Client: {"Type": "c2s","Seq":0,"ID":"<mid>"}
    Note over Client,UDP Server: Kickoff message
    Client->>+UDP Server: {"Type": "c2s","Seq":0,"ID":"<mid>"}
    par Send ping packets for 5s
        loop Every ~25ms
            UDP Server->>+Client: Send Seq=N with LastRTT
        end
    and Reply to ping packets
        Client-->>Client: (optional) Read LastRTT
        Client-->>-UDP Server: Send ping back as-is
        activate UDP Server
        UDP Server-->>-UDP Server: Compute RTT
    end
    Note over UDP Server: Stop sending after 5s
    activate Client
    Client-->>-Client: Wait 3*LastRTT
    Client->+HTTP Server: /result?access_token=<...>
    HTTP Server-->>HTTP Server: Verify access_token
    HTTP Server-->>-Client: Send JSON summary
```