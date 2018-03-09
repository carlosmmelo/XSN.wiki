If your Masternode server is not running, start your remote daemon from your VPS:

```
~/.xsncore/xsnd
```

Confirm that remote server is on the correct block by issuing
```
~/.xsncore/xsn-cli getinfo
```
and comparing with the official explorer at https://explorer.xsn.org/chain/XSN (to be released).

### Verify that Masternodes actually started:

VPS

```
~/.xsncore/xsn-cli masternode status
```

Local Wallet:

In Debug Console type:
```
masternode status
```

You should see something like this:
```
{
    "outpoint" : "<collateral_output>-<collateral_output_index>",
    "service" : "<ipaddress>:<port>",
    "pubkey" : "<15000 XSN address>",
    "status" : "Masternode successfully started"
}
```

Command output should have `"Masternode successfully started"` in its `status` field now. If it says "not capable" instead, you should check your config again.