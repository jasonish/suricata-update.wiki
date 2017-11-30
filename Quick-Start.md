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

Now run `suricata-update` again.

## Discover Available Rule Sources

First update the rule source index with the `update-sources` command, for example:
```
suricata-update update-sources
```

Then list the sources from the index. Example:
```
suricata-update list-sources
```

Now lets at the `ptresearch/attackdetection` ruleset:
```
suricata-update enable-source ptresearch/attackdetection
```
And update your rules again:
```
suricata-update
```
> Note that enabling a source changes the default behaviour of using Emerging Threats Open when no other source has been configured. So after enabling our first source, Emerging Threats Open will no longer be downloaded.

Now we want to add Emerging Threats back, but this time we will choose the Pro ruleset. Using `list-sources` we can see it exists with the name `et/pro`:
```
suricata-update enable-source et/pro
```
Make sure to have your Emerging Threats Pro access code ready as you will be prompted for it.

Now run `suricata-update` againg to download Emerging Threats Pro along with the Attack Detection rules.

## List Enable Sources
```
suricata-update list-enabled-sources
```

## Disable a Source
```
suricata-update disable-source et/pro
```

Disabling a source keeps the source configuration but disables. This is useful when a source requires parameters such as a code that you don't want to lose, which would happen if you removed a source.

Enabling a disabled source re-enables without prompting for user inputs.

## Remove a Source
```
suricata-update remove-source et/pro
```
This removes the local configuration for this source. Re-enabling _et/pro_ will requiring re-entering your access code.
```
