---
title: Where a retry belongs
category: engineering
topic: Architecture
---

A delivery service can fail after the receiver has finished its work but before the sender receives a response. The sender sees a timeout. The receiver may already have sent an invoice or moved a shipment.

Give each delivery a stable identifier and record the result alongside the work it triggers. If the same delivery comes back, the receiver can return the recorded result. Set a retry budget and keep the final failure visible so an operator can decide whether to replay it.
