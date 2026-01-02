# ESPHome Thermal Printer for Home Assistant

![Home Assistant](homeassistant%20logo.png)

A complete ESPHome-based thermal printer integration for Home Assistant with **25+ custom actions** for printing text, QR codes, barcodes, ASCII art, and more.

> 📢 **Community Discussion:** [Home Assistant Forum Thread](https://community.home-assistant.io/t/fully-esphome-ttl-thermal-printer/904742)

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

#### Microcontroller Options
- **Waveshare ESP32-S3-Zero** (recommended)
- **ESP32-C3 Super Mini** (alternative)
- **ESP32-S3 DevKit-C-1** (used in this build)

#### Thermal Printer
- **Size**: 58mm embedded thermal printer
- **Speed**: 60mm/s print speed
- **Power**: TTL DC 5-9V
- **Protocol**: ESC/POS commands
- **Interface**: Serial/UART communication

#### Additional Components
- **NeoPixel RGB LED** - Status indicator (GPIO21)
- **USB Type-C** - Power and programming (screwable port recommended)
- **Wiring & Shrink Tube** - For clean assembly

### Connections

#### Serial Communication (UART)
- **GPIO1 (TX)** → Printer RX (sends commands)
- **GPIO2 (RX)** → Printer TX (receives status)
- **GPIO3** → DTR/RST control signals (optional)
- **GPIO10** → RTS ready signal (optional)
- **Baud Rate**: 9600, 8N1

#### Power & LED
- **5V** → Printer power (from USB-C)
- **GND** → Common ground
- **GPIO21** → NeoPixel RGB LED (status indicator)

### Power Supply
- **Input**: USB Type-C (5V)
- **Printer**: 5-9V DC (supplied from USB 5V)
- **Current**: ~2A recommended for reliable operation

### Wiring Diagram
See `pic/direct wiring board.jpg` for detailed wiring reference and assembly photos in `/pic` directory.

## 📦 Installation

### 1. Prerequisites
- Home Assistant with ESPHome integration
- ESPHome command-line tool (optional for local compilation)
- Thermal printer with ESC/POS protocol support

### 2. Configuration

#### Clone or Download
```bash
git clone https://github.com/lyntoo/esphome-thermal-printer.git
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

## ⚠️ Important Notes

### ASCII Art Alignment
Some ASCII art logos may appear slightly misaligned due to ESC/POS command specifications and character spacing. This is normal behavior and depends on your specific printer model's character set implementation.

### Customization
The YAML configuration includes comments marked with `# change me` throughout the code. These indicate values you may want to customize for your specific setup:
- Text formatting defaults
- Line spacing preferences
- ASCII art positioning
- Barcode dimensions
- QR code sizing

### Printer Compatibility
While this project uses ESC/POS commands (industry standard), some printers may have slight variations in command implementation. Test all functions with your specific printer model and adjust timing/commands if needed.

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

## 💬 Community

### Forum Discussion
Join the conversation on the Home Assistant Community Forum:
- 📢 [ESPHome TTL Thermal Printer Thread](https://community.home-assistant.io/t/fully-esphome-ttl-thermal-printer/904742)
- Share your builds, ask questions, and help others
- Request new features or report issues

### Feature Requests
Community members have expressed interest in:
- Monochrome bitmap printing from Home Assistant
- Image conversion and dithering support
- Custom font support
- Additional barcode formats

Feel free to contribute implementations of these features!

### Showcase Your Build
Built this project? Share your experience:
- Post photos in the forum thread
- Share automation ideas
- Document your custom modifications

## 📄 License

This project is provided as-is for educational and personal use.

## 🙏 Credits

- Built with [ESPHome](https://esphome.io/)
- Designed for [Home Assistant](https://home-assistant.io/)
- ESC/POS protocol reference
- Community feedback and testing

## 📧 Support

For issues and questions:
- Open an issue on GitHub
- Check ESPHome documentation
- Join Home Assistant community forums

---

**Made with ❤️ for the Home Assistant community**
