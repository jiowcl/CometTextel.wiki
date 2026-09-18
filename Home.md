# Home  

Welcome to the CometTextel wiki!

## Quick Start  

```cpp
#include "comettextel/comettextel.hpp"

#include <iostream>

int main()
{
    comettextel::GsmModem modem;
    comettextel::SerialConfig config;
    config.baud_rate = 115200;

    if (const auto ec = modem.open_and_init("COM3", config); ec) {
        std::cerr << "open/init failed: " << ec.message() << '\n';
        return 1;
    }

    comettextel::Message message;
    message.service_center = "886932000000";
    message.peer_address = "886912345678";
    message.coding = comettextel::DataCoding::Ucs2;
    message.user_data = "Hello from CometTextel";

    if (const auto ec = modem.send_message(message); ec) {
        std::cerr << "send failed: " << ec.message() << '\n';
        return 2;
    }

    return 0;
}
```

Or run the bundled example:

```bash
comettextel_send_example COM3 886932000000 886912345678 "Hello"
```

The differences between the open source and Pro versions.  

| Feature | Open Source | Professional |
| --- | --- | --- |
| PDU / Modem       | V | V |
| Single Send       | V | V |
| Outbound Queue    |   | V |
| Retry / Backoff   |   | V |
| Logging           |   | V |
| Background Worker |   | V |
| Multi-Modem Pool  |   | V |
| Health Monitor    |   | V |
| Rate Limiting     |   | V |
| REST API          |   | V |
| Webhook           |   | V |
| Dashboard         |   | V |