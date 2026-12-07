# Tozed G202 Analysis

The ZLT G202 is a dual-band Wi-Fi 5 (802.11ac) GPON Optical Network Unit (ONU) modem and wireless router designed for fiber-to-the-home connections. Under the hood, it runs on a 1 GHz ZTE ZX279128S ARM Cortex-A9 processor paired with 128 MiB of DDR3 RAM and 128 MiB of NAND flash storage. For wireless connectivity, it uses dual MediaTek radio chips (MT7603E for 2.4 GHz and MT7613E for 5 GHz) with external antennas, while physical interfaces typically include an SC/APC GPON fiber port, Gigabit Ethernet LAN ports, and a VoIP telephone port.

## User levels

The device has the following user levels:

- User (`admin`)
- Tech (`tech`)
- Super Admin (`superadmin`)

## UART

Device has an exposed UART interface you can wire it like this with the green pon connector on top [ 5V | GND | TX | RX]

## Telnet

Telnet on this device sucks even after enabling telnet on configuration device still won't allow connection because of the *ServCtrl* table a workaround for this is to first login via uart and run `iptables -F srvcntrl`

## Firmware modification

### Configuration XML layout

Configuration entries are represented as tables containing rows of named values. This schematic example uses placeholder data:

```xml
<DB>
  <Tbl name="ExampleTable" RowCount="1">
    <Row No="0">
      <DM name="Name" val="Example"/>
      <DM name="Enable" val="1"/>
    </Row>
  </Tbl>
</DB>
```

## Compiling

```bash
sudo mkfs.jffs2 -r rootfs_extracted -o rootfs0_patched_v8.jffs2 -e 0x20000 -n -l
```

It is noted to check the uid before compressing back the jffs2 partition

### Flashing

```bash
tftp 0x44000000 {FILE_NAME}

nand erase 0x1000000 0x1e00000

nand write 0x44000000 0x1000000 {SIZE}

reset
```

## Switching between GPON and EPON

The device already supports automatic switching. Connect it to the appropriate port and configure the settings (PPoe).

*Copyright Allen Cruiz*