# Most Active Cookie

A small Python command-line program that reads a cookie log CSV and prints the cookie or cookies with the most visits on a selected date. Timestamps are grouped by their UTC date, and ties are all printed.

## Usage

```bash
git clone https://github.com/SelenTan/most-active-cookie.git
cd most-active-cookie
python3 ./most_active_cookie cookie_log.csv -d 2018-12-09
```

Replace the example date with a date in `YYYY-MM-DD` format. The program uses only the Python standard library.

## Example output

```text
AtY0laUfhglK3lC7
```
