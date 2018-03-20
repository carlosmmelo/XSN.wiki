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

#### First Run your MN from yur local QT Wallet (UI) by going to the Masternode Tab > My Masternodes and click on `Start Missing` button to start not running MNs.

In Debug Console type:
```
masternode list-conf
```

You should see something like this:

![MN info](https://image.ibb.co/j3z8Nx/Screen_Shot_2018_03_19_at_11_15_59_PM.png)

Command output should have `"Masternode successfully started"` in its `status` field now. If it says "not capable" instead, you should check your config again.