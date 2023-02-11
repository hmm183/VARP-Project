# VARP-Project

A Python Tkinter desktop hotel management application backed by a local MySQL database.

## Features

- **User Authentication:** Sign-up and login flow with email OTP verification via SMTP (`smtplib`).
- **Room Reservations:** Check-in booking, reservation search, and guest check-out.
- **Valet Parking:** Vehicle parking entry, lookup, and check-out tracking.
- **Food & Drinks Ordering:** Multi-page menu selection, billing calculation, and QR code payment display (`gpay.png`).
- **Location & Feedback:** Nearest branch lookup by pincode (via Google Maps) and external rating link.
- **Background Audio:** Toggleable ambient hotel audio (`music_for_hotel.wav` using `winsound` on Windows).

## Project Structure

- `varp project(VSE).py` — Main Tkinter hotel management GUI application
- `sl page tk(binary).py` — Alternate Tkinter GUI build
- `setup.py` — MySQL database and table setup script
- `*.png`, `*.jpeg`, `music_for_hotel.wav` — UI assets, menu item images, payment QR code, and audio
- `LICENSE` — GNU Affero General Public License v3.0

## Setup & Usage

1. **Prerequisites:** Python 3 (Windows, for `winsound`) and a running local MySQL server.
2. **Install dependencies:**
   ```bash
   pip install mysql-connector-python pillow
   ```
3. **Configure credentials:** Replace the `"your password"` and `"your email"` placeholders (and database settings, if needed) in `setup.py`, `varp project(VSE).py`, and `sl page tk(binary).py` with your local MySQL and SMTP credentials.
4. **Initialize the database and run:**
   ```bash
   python setup.py
   python "varp project(VSE).py"
   ```

## License

This project is licensed under the GNU Affero General Public License v3.0. See [LICENSE](LICENSE) for details.
