## Install Suricata-Update

As this quick start refers to a development branch of Suricata-Update, it must be installed with the following command:
```
pip install --upgrade https://github.com/jasonish/suricata-update/archive/source-index.zip
```

## Update Your Rules

The default behaviour without any configuration is to update the rules using the Emerging Threats Open ruleset:
```
suricata-update
```

This will likely fail while testing the rules with Suricata as the default Suricata configuration does not enable the modbus, dnp3, ntp, and nfs rules by default. These rule groups can be disabled by creating a _/etc/suricata/disable.conf_ that contains the following:
```
group: dnp3-events
group: modbus-events
group: ntp-events
group: nfs-events
```