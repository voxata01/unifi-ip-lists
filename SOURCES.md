# UniFi list sources

See status.json for URLs, last successful retrieval and source counts. The snapshots
directory holds normalized IPv4 data. Both outputs remove nonpublic ranges and
combine contiguous networks only when coverage is unchanged. Dates appear in UTC.

* doh.txt includes HaGeZi DNS blocklists (GPL-3.0, see GPL-3.txt) and public resolver
  addresses. The modified DoH list and its build instructions in .github/workflows/feeds.yml
  are distributed under GPL-3.0. Use only on TCP and UDP destination port 443.
* vpn.txt combines X4BNet VPN networks, SecOps Institute Tor relays (public Tor data
  via dan.me.uk and Tor Project), Joe12387 open-source-vpn-ip-lists (CC0), and
  Cloudflare WARP ingress ranges. X4BNet uses IPLocate data https://www.iplocate.io/
  under https://creativecommons.org/licenses/by-sa/4.0/ . The modified combined VPN
  data is shared under CC BY-SA 4.0. Shared IPs can also serve unrelated applications.

## MIT notices for X4B and SecOps

Copyright (c) 2026 X4B (Mathew Heard)

Copyright (c) 2023 SecOps - Institute of Information Security

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
