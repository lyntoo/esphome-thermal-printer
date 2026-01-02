# ESPHome Thermal Printer for Home Assistant

![Home Assistant](homeassistant%20logo.png)

A complete ESPHome-based thermal printer integration for Home Assistant with 20+ custom actions for printing text, QR codes, barcodes, ASCII art, and more.

## 🎯 Features

### Text Printing
- **Simple Text** - Print plain text with automatic line feeds
- **Centered Text** - Center-aligned text printing
- **Large Text** - Double-height text for emphasis
- **Styled Text** - Print with bold, underline, and inverted styles

### Graphics & Codes
- **QR Codes** - Generate and print QR codes (up to 512 characters)
- **Barcodes** - Print Code39, Code128, and UPC barcodes
- **ASCII Art** - Built-in Home Assistant logo, Tux penguin, and weather icons

### Formatting Controls
- **Alignment** - Left, center, or right text alignment
- **Inverted Mode** - White text on black background
- **Upside Down Mode** - Rotate text 180 degrees
- **Line Feeds** - Control spacing with configurable line feeds

### Weather Printing
Print weather reports with ASCII art icons for:
- ☀️ Sunny
- ⛅ Partly Cloudy
- ☁️ Cloudy
- 🌧️ Rainy
- ⛈️ Stormy
- 🌨️ Snowy

### Paper Management
- **Feed Paper** - Advance paper by specified lines
- **Cut Paper** - Trigger paper cutter (if equipped)

## 🔧 Hardware

### Components
- **ESP32-S3 DevKit-C-1** - Main controller
- **58mm Thermal Printer** - ESC/POS compatible thermal printer
- **NeoPixel RGB LED** - Status indicator (GPIO21)

### Connections
- **UART TX** (GPIO1) → Printer RX
- **UART RX** (GPIO2) → Printer TX
- **RTS Control** (GPIO10) → Printer ready signal
- **NeoPixel LED** (GPIO21) → Status indicator
- **Baud Rate**: 9600, 8N1

### Wiring Diagram
See `pic/direct wiring board.jpg` for wiring reference.

## 📦 Installation

### 1. Prerequisites
- Home Assistant with ESPHome integration
- ESPHome command-line tool (optional for local compilation)
- Thermal printer with ESC/POS protocol support

### 2. Configuration

#### Clone or Download
```bash
git clone https://github.com/YOUR_USERNAME/esphome-thermal-printer.git
cd esphome-thermal-printer
```

#### Setup Secrets
```bash
# Copy the example secrets file
cp secrets.yaml.example secrets.yaml

# Edit with your configuration
nano secrets.yaml
```

Required secrets:
- `wifi_ssid` - Your WiFi network name
- `wifi_password` - Your WiFi password
- `static_ip_thermal_printer` - Static IP for the printer (e.g., 10.0.0.150)
- `ap_ssid_thermal_printer` - Fallback AP name
- `ap_password_thermal_printer` - Fallback AP password
- `api_encryption_key_thermal_printer` - Generate with `esphome encryption-key`
- `ota_password_thermal_printer` - Secure OTA update password

#### Generate API Encryption Key
```bash
esphome encryption-key
```

#### Compile and Upload
```bash
# Validate configuration
esphome config esphome-thermal-printer.yaml

# Compile and upload (first time via USB)
esphome run esphome-thermal-printer.yaml

# Subsequent updates via OTA
esphome run esphome-thermal-printer.yaml --device 10.0.0.XXX
```

### 3. Add to Home Assistant
The device will automatically appear in Home Assistant:
1. Go to **Settings** → **Devices & Services**
2. Look for **ESP Thermal Printer**
3. Configure and assign to a room/area

## 🚀 Usage

### Basic Actions

#### Print Simple Text
```yaml
service: esphome.esp_thermal_printer_print_text
data:
  message: "Hello from Home Assistant!"
```

#### Print Centered Text
```yaml
service: esphome.esp_thermal_printer_print_centered
data:
  message: "=== RECEIPT ==="
```

#### Print Large Text
```yaml
service: esphome.esp_thermal_printer_print_large
data:
  message: "IMPORTANT!"
```

#### Print Styled Text
```yaml
service: esphome.esp_thermal_printer_print_styled_text
data:
  message: "Bold and underlined"
  bold: true
  underline: true
  inverted: false
```

### QR Codes & Barcodes

#### Print QR Code
```yaml
service: esphome.esp_thermal_printer_print_qr_code
data:
  text: "https://home-assistant.io"
  size: 6  # Size 3-8 (larger = bigger QR code)
```

#### Print Barcode
```yaml
service: esphome.esp_thermal_printer_print_barcode
data:
  barcode_data: "123456789012"
  barcode_type: 73  # 73=Code128, 69=Code39, 65=UPC-A
  height: 80
  width: 2  # 2-4 (dot width multiplier)
```

### ASCII Art

#### Print Home Assistant Logo
```yaml
service: esphome.esp_thermal_printer_print_ha_logo
```

#### Print Tux (Linux Penguin)
```yaml
service: esphome.esp_thermal_printer_print_tux
```

#### Print Weather Icon
```yaml
service: esphome.esp_thermal_printer_print_weather_icon
data:
  condition: "sunny"  # sunny, cloudy, rainy, snowy, stormy, partly_cloudy
```

### Formatting Controls

#### Set Alignment
```yaml
service: esphome.esp_thermal_printer_set_alignment
data:
  alignment: 1  # 0=Left, 1=Center, 2=Right
```

#### Enable Inverted Mode (White on Black)
```yaml
service: esphome.esp_thermal_printer_set_inverted_mode
data:
  enabled: true
```

#### Enable Upside Down Mode
```yaml
service: esphome.esp_thermal_printer_set_upside_down_mode
data:
  enabled: true
```

### Paper Management

#### Feed Paper
```yaml
service: esphome.esp_thermal_printer_feed_paper
data:
  lines: 5  # Number of lines to feed
```

#### Cut Paper (if supported)
```yaml
service: esphome.esp_thermal_printer_cut_paper
```

## 📋 Complete Action Reference

| Action | Description | Parameters |
|--------|-------------|------------|
| `print_text` | Print plain text | `message` (string) |
| `print_centered` | Print centered text | `message` (string) |
| `print_large` | Print double-height text | `message` (string) |
| `print_styled_text` | Print with formatting | `message`, `bold`, `underline`, `inverted` |
| `print_qr_code` | Generate QR code | `text` (string), `size` (3-8) |
| `print_barcode` | Print barcode | `barcode_data`, `barcode_type` (65/69/73), `height`, `width` |
| `print_ha_logo` | Print HA ASCII logo | None |
| `print_tux` | Print Tux penguin | None |
| `print_weather_icon` | Print weather symbol | `condition` (string) |
| `set_alignment` | Set text alignment | `alignment` (0/1/2) |
| `set_inverted_mode` | Toggle white-on-black | `enabled` (bool) |
| `set_upside_down_mode` | Rotate 180° | `enabled` (bool) |
| `feed_paper` | Advance paper | `lines` (int) |
| `cut_paper` | Trigger cutter | None |

## 🎨 Example Automations

### Print Weather Report
```yaml
automation:
  - alias: "Morning Weather Print"
    trigger:
      - platform: time
        at: "07:00:00"
    action:
      - service: esphome.esp_thermal_printer_print_centered
        data:
          message: "=== DAILY WEATHER ==="
      - service: esphome.esp_thermal_printer_print_weather_icon
        data:
          condition: "{{ states('weather.home') }}"
      - service: esphome.esp_thermal_printer_print_text
        data:
          message: "Temperature: {{ states('sensor.outdoor_temperature') }}°C"
      - service: esphome.esp_thermal_printer_feed_paper
        data:
          lines: 3
```

### Print Shopping List
```yaml
automation:
  - alias: "Print Shopping List"
    trigger:
      - platform: event
        event_type: mobile_app_notification_action
        event_data:
          action: print_shopping_list
    action:
      - service: esphome.esp_thermal_printer_print_ha_logo
      - service: esphome.esp_thermal_printer_print_centered
        data:
          message: "SHOPPING LIST"
      - service: esphome.esp_thermal_printer_feed_paper
        data:
          lines: 1
      # Loop through shopping list items
      - repeat:
          for_each: "{{ state_attr('todo.shopping_list', 'items') }}"
          sequence:
            - service: esphome.esp_thermal_printer_print_text
              data:
                message: "• {{ repeat.item.summary }}"
      - service: esphome.esp_thermal_printer_feed_paper
        data:
          lines: 5
```

### Print QR Code for WiFi Guest Access
```yaml
script:
  print_guest_wifi:
    sequence:
      - service: esphome.esp_thermal_printer_print_centered
        data:
          message: "=== GUEST WIFI ==="
      - service: esphome.esp_thermal_printer_print_qr_code
        data:
          text: "WIFI:T:WPA;S:{{ wifi_guest_ssid }};P:{{ wifi_guest_password }};;"
          size: 6
      - service: esphome.esp_thermal_printer_print_text
        data:
          message: "Network: {{ wifi_guest_ssid }}"
      - service: esphome.esp_thermal_printer_feed_paper
        data:
          lines: 5
```

## 🔒 Security

- **Never commit `secrets.yaml`** to version control
- Use strong passwords for OTA updates
- Generate unique API encryption keys for each device
- Consider network segmentation for IoT devices
- Use static IPs for reliable operation

## 🐛 Troubleshooting

### Printer Not Responding
- Check UART wiring (TX/RX may be swapped)
- Verify baud rate matches printer (default: 9600)
- Check RTS pin connection (GPIO10)
- Ensure printer has power and paper loaded

### Garbled Text
- Verify correct baud rate (9600)
- Check for loose connections
- Try ESC/POS reset: `ESC @ (0x1B 0x40)`

### OTA Update Fails
- Verify OTA password in secrets.yaml
- Check device is online: `ping 10.0.0.XXX`
- Try USB cable for recovery

### QR Codes Not Scanning
- Increase size parameter (try 6-8)
- Ensure good contrast (clean print head)
- Check QR data length (<512 characters)

## 📸 Gallery

Build process and final assembly photos available in `/pic` directory:
- ESP32-S3 wiring
- Printer assembly
- Final project photos
- Print test examples

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Test your changes thoroughly
4. Submit a pull request

## 📄 License

This project is provided as-is for educational and personal use.

## 🙏 Credits

- Built with [ESPHome](https://esphome.io/)
- Designed for [Home Assistant](https://home-assistant.io/)
- ESC/POS protocol reference

## 📧 Support

For issues and questions:
- Open an issue on GitHub
- Check ESPHome documentation
- Join Home Assistant community forums

---

**Made with ❤️ for the Home Assistant community**
