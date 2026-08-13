## About

BlueSCSI Toolbox is a set of apps for vintage computers that uses SCSI Vendor commands to interact with the BlueSCSI. It allows the Host machine to do things like Change CD's, get or send files, and connect to Wi-Fi.

BlueSCSI Toolbox is currently on 5 platforms: Classic Macintosh, Amiga, NeXT, BeOS, and DOS/Win.

For BlueSCSI Toolbox usage, see [[Toolbox]]. The documentation below is for Toolbox Application Developers.

## Identifying a valid BlueSCSI 

A BlueSCSI Toolbox app must correctly identify that is talking to a BlueSCSI.

* Scan the SCSI bus by sending an `Inquiry` `0x12` command.
* Check the `Inquiry` vendor response. It will contain a text representation of the BlueSCSI Firmware version, eg: `BlueSCSIv2024.05.22`
  - Note: Some drive types can not support this additional vendor data such as Networking or ZIP drives.
* Check the BlueSCSI Toolbox API Version (uint8) to ensure your app supports the API version. (See Versions below)
* Once a BlueSCSI drive is found, send a `MODE SENSE` `0x1A` command for page `0x31`. Validate it against the `BlueSCSIVendorPage` (see: [lib/SCSI2SD/src/firmware/mode.c](https://github.com/BlueSCSI/BlueSCSI-v2/blob/19633f4fc952ec90c7ccf8666947e09b34c6bab0/lib/SCSI2SD/src/firmware/mode.c#L249))
* To find all other devices this BlueSCSI is emulating (including Networking or ZIP) send the `BLUESCSI_TOOLBOX_LIST_DEVICES` command.
  - Note: there maybe be more than one BlueSCSI on the bus, so scan the rest of the ID's that are not handled by this BlueSCSI.

## Versions

The current BlueSCSI Toolbox API Version is `0`. If the version is not available or unset it is safe to assume it is 0.

Toolbox Apps must check the version to understand the compatibility of the APIs they are using. They also must give the user actionable error messages about updating the firmware or Toolbox app. This will be enforced when version 1 onward.

Version `1` is in active development. All breaking changes will be documented in GitHub Issues and Pull Requests with the Toolbox tag.

## Main Features

Below is a high level overview of the main features available with BlueSCSI Toolbox. See the Commands section for detailed information on each command.

### Shared Directory

All file transfer operations (count, list, get, send) operate on the `ToolBoxSharedDir` configured in `bluescsi.ini` (default `/shared`). If the directory does not exist, BlueSCSI will automatically create it on the first file operation. If the directory cannot be created, the command returns `CHECK_CONDITION` with `ILLEGAL_REQUEST`.

The working directory can be overridden at runtime using the `SET_WORKING_DIR` subcommand (see `0xD9` Metadata below).

### Receiving Files

The Host machine can read files directly off the SD card and write them to the Host.

To receive files 
* Count and list the files with BLUESCSI_TOOLBOX_COUNT_FILES `0xD2` and BLUESCSI_TOOLBOX_LIST_FILES `0xD0`.
* Use the file index and byte offset to transfer the desired file with BLUESCSI_TOOLBOX_GET_FILE `0xD1`.

### Sending Files

Sending files from the Host to the SD card is a three-step process: 

* BLUESCSI_TOOLBOX_SEND_FILE_PREP `0xD3` to prepare a file on the SD card for receiving.
* BLUESCSI_TOOLBOX_SEND_FILE_10 `0xD4` to send the actual data of the file.
* BLUESCSI_TOOLBOX_SEND_FILE_END `0xD5` to close the file.

### CD Changer

CD Changer allows you to list CD's of the currently selected target when using a CD Dir (eg: `CD3` on the root of the SD card). 

Apps must handle multiple CD drives on one (or many) BlueSCSI's on the same SCSI chain.

* Count and list the current CD's BLUESCSI_TOOLBOX_COUNT_CDS `0xDA` BLUESCSI_TOOLBOX_LIST_CDS `0xD7`.
* Set the Next CD by calling BLUESCSI_TOOLBOX_SET_NEXT_CD `0xD8`
* Instruct the Host operating system that the CD has changed.

### WiFi

If your BlueSCSI has a Pico-W you can use it as a network adapter (on compatible hosts). The WiFi Toolbox commands allow you to scan for and join WiFi access points. 

## Commands

**NOTE**: All Toolbox commands CDB(Command Descriptor Block) length is `10`.

### BLUESCSI_TOOLBOX_COUNT_FILES `0xD2`

Counts the number of files in the `ToolBoxSharedDir` (default `/shared`). The purpose is to allow the host program to know how much data will be sent back by the List files function.

This can be sent to any valid BlueSCSI target.

Example CDB:

```
D2:00:00:00:00:00:00:00:00:00
```

Example Response
```
00000000  08                                               '.'
```

### BLUESCSI_TOOLBOX_LIST_FILES `0xD0`

Returns a list of files in the `ToolBoxSharedDir` (Default `/shared`) in the following 40 byte struct:

```c
typedef struct {
    unsigned char index;   /* byte 00: file index in directory */
    unsigned char type;    /* byte 01: type 0 = file, 1 = directory */
    char name[33];         /* byte 02-34: filename (32 byte max) + space for NUL terminator */
    unsigned char size[5]; /* byte 35-39: file size (40 bit big endian unsigned) */
} ToolboxFileEntry;
```

**NOTE**: File names are truncated to 32 chars - but can still be transferred.
**NOTE**: You may need to convert characters that are valid file names on FAT32/ExFat to support the hosts native character encoding and file name limitations.
**NOTE**: Currently the response is limited to 100 entries, Will return 
**NOTE**: BlueSCSI only transfers as many entries as are actually present. You should request the file count first, then size your receive buffer to match that number of entries.

Example CDB:
```
D0:00:00:00:00:00:00:00:00:00
```

Example Response:
```
00000000  00:01:6c:69:73:74:2e:74:78:74:00:00:00:00:00:00  '..list.txt......'
00000010  00:00:00:00:00:00:00:00:00:00:00:00:00:00:00:00  '................'
00000020  00:00:00:00:00:00:5f:9b:01:01:61:6d:65:6e:64:2d  '......_...amend-'
00000030  33:36:62:2e:73:69:74:00:00:00:00:00:00:00:00:00  '36b.sit.........'
00000040  00:00:00:00:00:00:00:00:00:00:00:00:00:00:b1:87  '................'
... snip ...
```

### BLUESCSI_TOOLBOX_GET_FILE `0xD1`

Transfers a file from the `ToolBoxSharedDir` (Default `/shared`) to the Host computer.

**CDB Format:**

| Byte | Description                                                |
|------|------------------------------------------------------------|
| 0    | Command (0xD1)                                             |
| 1    | File index (from LIST_FILES)                               |
| 2-5  | Block offset in file (4096-byte blocks, big endian)        |
| 6    | Block count (0 = 1 for backward compatibility)             |
| 7-8  | Reserved (set to 0)                                        |
| 9    | Control                                                    |

**Block Count (CDB[6]):** When `CAP_LARGE_TRANSFERS` capability is present, clients can request multiple 4KB blocks per command by setting `CDB[6]` to the desired count. For backwards compatibility, `CDB[6] = 0` is treated as 1 block.

Example CDB (single block, legacy):
```
D1:07:00:00:00:00:00:00:00:00
```

Example CDB (16 blocks = 64KB at offset 0):
```
D1:07:00:00:00:00:10:00:00:00
```

Example response (This is some text in a test file):
```
00000000  74:65:73:74:66:69:6c:65:0a                       'testfile.'
```

**NOTE**: When offset is `0` the file is opened. When the last block is read it is closed. You must always start a transfer by requesting offset `0`, and close the transfer by requesting the final block number.

**NOTE**: When the final block of the file is smaller than 4096 bytes, the transfer will only be as many bytes as remain in the file. You must retrieve the file size with BLUESCSI_TOOLBOX_LIST_FILES first, calculate the number of blocks to transfer, and for the final block size your receive buffer to match the size of the final block (file size modulo 4096).

### BLUESCSI_TOOLBOX_TOGGLE_DEBUG `0xD6`

Enable or disable Debug logs. Also allows you to get the current status.

If `CDB[1]` is set to `0` it is the subcommand Set Debug. The value of `CDB[2]` is used as the boolean value for the debug flag.

If `CDB[1]` is set to `1` it is the subcommand Get Debug. The boolean value is sent as a 1 byte value.

**NOTE**: Debug logs significantly decrease performance while enabled. When your app enables debug you MUST notify them of the decreased performance. 

Example CDB (disable debug):
```
D6:00:01:00:00:00:00:00:00:00
```

Example CDB (debug status):
```
D6:01:0:00:00:00:00:00:00:00
```

Example response (debug on):
```
00000000  01                                               '.       '
```

### BLUESCSI_TOOLBOX_SEND_FILE_PREP `0xD3`

Prepares a file on the SD card in the `ToolBoxSharedDir` (Default `/shared`) for receiving.

The file name is 33 char name sent in the SCSI data, null terminated. The name should only contain valid characters for file names on FAT32/ExFAT.

If the file is not able to be created a `CHECK_CONDITION` `ILLEGAL_REQUEST` is set as the sense.

Example CDB (create a file named `newfile.txt`):
```
D3:00:00:00:00:00:00:00:00:00
newfile.txt\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0\0 # File name In SCSI Data, padded to 33 bytes.
```

### BLUESCSI_TOOLBOX_SEND_FILE_10 `0xD4`

Receive data from the host and write to the file prepared by `BLUESCSI_TOOLBOX_SEND_FILE_PREP`.

**CDB Format:**

| Byte | Description                                                    |
|------|----------------------------------------------------------------|
| 0    | Command (0xD4)                                                 |
| 1-2  | Byte count (legacy mode, big endian) - see encoding modes below |
| 3-5  | Block offset in file (512-byte blocks, big endian)             |
| 6    | Block count (new mode) - 0 = use legacy CDB[1-2] encoding      |
| 7-8  | Reserved (set to 0)                                            |
| 9    | Control                                                        |

#### Encoding Modes

This command supports two encoding modes for **backwards compatibility**:

**Legacy Mode (CDB[6] = 0):**
- Transfer size is specified in `CDB[1..2]` as a raw byte count (big endian)
- Maximum transfer: 65,535 bytes per command
- Used by older Toolbox clients

**Block Mode (CDB[6] > 0):**
- Transfer size = `CDB[6]` × 512 bytes
- `CDB[1..2]` is ignored
- Maximum transfer: 255 × 512 = 130,560 bytes (~127KB) per command
- Recommended for new implementations when `CAP_LARGE_SEND` capability is present

**Backwards Compatibility:** Firmware that supports block mode will automatically detect which mode the client is using based on `CDB[6]`. Old clients always send `CDB[6] = 0`, so they continue to work unchanged. New clients should check for `CAP_LARGE_SEND` capability before using block mode.

If the file has a write error, sense will be set as `CHECK_CONDITION` `ILLEGAL_REQUEST`. You may try to resend the block or fail and call `BLUESCSI_TOOLBOX_SEND_FILE_END`.

Example CDB (legacy mode, send 512 bytes at block offset 0):
```
D4:02:00:00:00:00:00:00:00:00
```

Example CDB (block mode, send 127 blocks = 65,024 bytes at block offset 0):
```
D4:00:00:00:00:00:7F:00:00:00
```

**NOTE**: For optimal performance, use `CAP_LARGE_SEND` capability detection and block mode encoding when available. This can significantly improve upload speeds on vintage hardware.

### BLUESCSI_TOOLBOX_SEND_FILE_END `0xD5`

Once the file is completely sent this command will close the file.

Example CDB (disable debug):
```
D5:00:00:00:00:00:00:00:00:00
```

### BLUESCSI_TOOLBOX_LIST_CDS `0xD7`

Lists all the files for the current directory for the selected SCSI ID target. Eg: When selecting SCSI ID 3 it will look for a `CD3` folder and list files from there. The structure is `ToolboxFileEntry`.

NOTE: Since there is no universal name for a CD image there is no filtering done on the lists of files.

### BLUESCSI_TOOLBOX_COUNT_CDS `0xDA`

Counts all the files for the current directory for the selected SCSI ID target. Eg: When selecting SCSI ID 3 it will look for a `CD3` folder and count files from there.

Same response as `BLUESCSI_TOOLBOX_COUNT_FILES`.

### BLUESCSI_TOOLBOX_SET_NEXT_CD `0xD8`

Sets the next CD to the index of the file in the current directory for the selected SCSI ID target. Eg: When selecting SCSI ID 3 it will look for a `CD3` folder and set the CD to the index of the file in that directory. 

`CDB[1]` - File index.

Example CDB (Set Next CD to file at index 7):
```
D8:07:00:00:00:00:00:00:00:00
```

**NOTE**: You may need to instruct the Host system that the CD has been switched.

### SCSI_NETWORK_WIFI_CMD `0x1C`

All Toolbox Wi-Fi commands use sub-commands under `0x1C`. Subcommands are under `CDB[1]`.  You should set `CDB[3]` and `CDB[4]` to the length of the data to be returned as a 16 bit number:

```
    length = sizeof(struct wifi_network_entry);

    cdb[0] = SCSI_NETWORK_WIFI_CMD;
    cdb[1] = SCSI_NETWORK_WIFI_CMD_INFO;
    cdb[3] = (unsigned char)((length >> 8) & 0xff);
    cdb[4] = (unsigned char)(length & 0xff);
```


#### SCSI_NETWORK_WIFI_CMD_SCAN `0x01`

Starts a Wi-Fi scan for access points. A 1 byte boolean value is returned if the scan was successfully started or not.

NOTE: This operation is async.

#### SCSI_NETWORK_WIFI_CMD_COMPLETE `0x02`

Check if the `SCSI_NETWORK_WIFI_CMD_SCAN` is finished. A 1 byte boolean value is returned.

#### SCSI_NETWORK_WIFI_CMD_SCAN_RESULTS `0x03`

Requires `SCSI_NETWORK_WIFI_CMD_COMPLETE` to be complete. If not it will send a `CHECK_CONDITION` sense code.

Contains a list of up to 10 `wifi_network_entry`:
```c
struct __attribute__((packed)) wifi_network_entry {
	char ssid[64];
	char bssid[6];
	int8_t rssi;
	uint8_t channel;
	uint8_t flags; // WIFI_NETWORK_FLAG_AUTH 0x1
	uint8_t _padding;
};
```

#### SCSI_NETWORK_WIFI_CMD_INFO `0x04`

Returns the current `wifi_network_entry` struct.

#### SCSI_NETWORK_WIFI_CMD_JOIN `0x05`

Instruct the Pico-W to join the Access Point information stored in `wifi_join_request`:

```c
struct __attribute__((packed)) wifi_join_request {
	char ssid[64];
	char key[64];
	uint8_t channel;
	uint8_t _padding;
};
```

NOTE: This operation is async.

## Unstable APIs

These APIs are not currently considered part of the major version of the API and may change before being added in.

### BLUESCSI_TOOLBOX_METADATA `0xD9`

The `0xD9` command is a metadata endpoint that uses subcommands in `CDB[1]` to provide various device information.

**CDB Format:**

| Byte | Description                                      |
|------|--------------------------------------------------|
| 0    | Command (0xD9)                                   |
| 1    | Subcommand                                       |
| 2-7  | Reserved (set to 0)                              |
| 8    | Allocation length (0 = 8 for backward compat)    |
| 9    | Control                                          |

**NOTE**: The allocation length in `CDB[8]` specifies the maximum number of bytes to return. For backward compatibility, a value of 0 is treated as 8. Values greater than 8 will return CHECK_CONDITION with ILLEGAL_REQUEST.

#### Subcommand `0x00` - List Devices

Responds with up to 8 bytes (limited by allocation length). Each byte's index corresponds to an ID on the SCSI bus. The BlueSCSI device responding to the command will set the value for each device ID it emulates to the `S2S_CFG_TYPE` corresponding to the device type, and fill `0xFF` for the device IDs it is not emulating.

The values possible for each byte are:

| S2S_CFG_TYPE | Description                    |
|--------------|--------------------------------|
| 0x00         | Fixed disk                     |
| 0x01         | Removable disk                 |
| 0x02         | Optical disc                   |
| 0x03         | Floppy disk                    |
| 0x04         | Magneto-optical disk           |
| 0x05         | Sequential access media (tape) |
| 0x06         | Network interface (DaynaPORT)  |
| 0x07         | ZIP100 disk                    |
| 0xFF         | No device                      |

Example CDB (request 8 bytes):
```
D9:00:00:00:00:00:00:00:08:00
```

Example Response:
```
00000000  ff:00:ff:02:06:07:00:ff                          '........'
```

This response indicates that the BlueSCSI responding is emulating a fixed disk at ID 1, an optical disc at ID 3, a DaynaPORT device at ID 4, a ZIP100 at ID 5, another fixed disk at ID 6, and will not respond on IDs 0, 2, and 7.

#### Subcommand `0x01` - Get Capabilities

Queries the device for its supported capabilities. This allows Toolbox applications to detect feature support without relying on version string parsing.

Responds with up to 8 bytes (limited by allocation length):

| Byte | Description                |
|------|----------------------------|
| 0    | API Version                |
| 1    | Capability Flags           |
| 2-7  | Reserved (set to 0)        |

**Capability Flags (Byte 1):**

| Bit | Flag                  | Description                                              |
|-----|-----------------------|----------------------------------------------------------|
| 0   | CAP_LARGE_TRANSFERS   | Supports transfers larger than 512 bytes for GET_FILE    |
| 1   | CAP_LARGE_SEND        | Supports block-mode encoding for SEND_FILE_10 (see 0xD4) |
| 2   | CAP_SET_WORKING_DIR   | Supports SET_WORKING_DIR subcommand (see 0xD9 subcommand 0x02) |
| 3-7 | Reserved              | Reserved for future use                                  |

**CAP_LARGE_TRANSFERS (bit 0):** When set, the device supports multi-block transfers for `BLUESCSI_TOOLBOX_GET_FILE` (`0xD1`). Clients can request multiple 4KB blocks per command using `CDB[6]`.

**CAP_LARGE_SEND (bit 1):** When set, the device supports block-mode encoding for `BLUESCSI_TOOLBOX_SEND_FILE_10` (`0xD4`). Clients can use `CDB[6]` to specify the transfer size in 512-byte blocks, enabling transfers up to ~127KB per command. This significantly improves upload performance. See the `0xD4` command documentation for encoding details.

**CAP_SET_WORKING_DIR (bit 2):** When set, the device supports the `SET_WORKING_DIR` subcommand (`0xD9` subcommand `0x02`), allowing the client to change the working directory for file operations at runtime.

Example CDB (request 8 bytes):
```
D9:01:00:00:00:00:00:00:08:00
```

Example Response (API version 0, supports large transfers, large sends, and set working dir):
```
00000000  00:07:00:00:00:00:00:00                          '........'
```

**NOTE**: If the device does not support this subcommand (returns CHECK_CONDITION), assume API version 0 and no capabilities (legacy device).

**Usage**: Toolbox applications should call this command after device discovery to determine which optimizations can be used:
- If `CAP_LARGE_TRANSFERS` is set, use multi-block requests for faster downloads
- If `CAP_LARGE_SEND` is set, use block-mode encoding (`CDB[6] > 0`) for faster uploads
- If `CAP_SET_WORKING_DIR` is set, use `SET_WORKING_DIR` to target a specific directory for file operations (e.g., `/` for firmware uploads)

#### Subcommand `0x02` - Set Working Directory

Changes the working directory for all file operations (count, list, get, send). This allows Toolbox applications to upload files to a specific directory on the SD card (e.g., `/` for firmware updates) instead of the default shared directory.

**NOTE**: This subcommand uses `CDB[8]` as the **data length** (not allocation length). The directory path is sent as SCSI DATA_OUT, not in the CDB.

**CDB Format:**

| Byte | Description                                      |
|------|--------------------------------------------------|
| 0    | Command (0xD9)                                   |
| 1    | Subcommand (0x02)                                |
| 2-7  | Reserved (set to 0)                              |
| 8    | Path length in bytes (max 64)                    |
| 9    | Control                                          |

The path is sent as a DATA_OUT transfer of `CDB[8]` bytes, null-terminated.

- Sending a non-empty path sets the override directory for all subsequent file operations.
- Sending an empty path (length 0 or empty string) resets to the default `ToolBoxSharedDir`.
- The override persists until reset or until the BlueSCSI is rebooted.

Example CDB (set directory to `/`, 1 byte path):
```
D9:02:00:00:00:00:00:00:01:00
```
Data: `/`

Example CDB (reset to default, 0 byte path):
```
D9:02:00:00:00:00:00:00:00:00
```

#### Subcommand `0x03` - Get Working Directory

Returns the current effective working directory for file operations as a null-terminated string. If an override has been set via `SET_WORKING_DIR`, that path is returned. Otherwise, the default `ToolBoxSharedDir` (typically `/shared`) is returned.

**CDB Format:**

| Byte | Description                                      |
|------|--------------------------------------------------|
| 0    | Command (0xD9)                                   |
| 1    | Subcommand (0x03)                                |
| 2-7  | Reserved (set to 0)                              |
| 8    | Allocation length (max bytes to return, max 256) |
| 9    | Control                                          |

The response is a DATA_IN transfer of `CDB[8]` bytes containing the null-terminated path, zero-padded to the allocation length.

Example CDB (request up to 64 bytes):
```
D9:03:00:00:00:00:00:00:40:00
```

Example Response (default directory):
```
00000000  2f:73:68:61:72:65:64:00                          '/shared.'
```

## Source

If there are any errors in the docs please refer to the source. Any clarifications or updates on the wiki is appreciated.

* https://github.com/BlueSCSI/BlueSCSI-v2/blob/main/src/BlueSCSI_Toolbox.cpp
* https://github.com/BlueSCSI/BlueSCSI-v2/blob/main/lib/SCSI2SD/src/firmware/network.c

## Using the BlueSCSI name or logo

If you would like permission to use the BlueSCSI logo or BlueSCSI name in your Toolbox application please reach out via our normal support channels.

**Note**: You may use verbiage in lines with "Compatible with BlueSCSI" if you don't wish to explicitly use the name or logo in your app.

## BlueSCSI v1

**Note** BlueSCSI Toolbox API v0. Only Get and Send files is supported on BlueSCSI v1.