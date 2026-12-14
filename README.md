# Discord Scam links
### A collection of phishing and malicious links that focuses on Discord scams.
___
| File | Description | Raw Link |
| :--- | :--- | :--- |
| [`domains.txt`](./domains.txt) | Malicious sites in txt format. | `https://raw.githubusercontent.com/NanduBit/Discord-Scam-Links/main/domains.txt` |
| [`domains.json`](./domains.json) | Malicious sites in json format. | `https://raw.githubusercontent.com/NanduBit/Discord-Scam-Links/main/domains.json` |
| [`official-domains.txt`](./official-domains.txt) | Legit Official Domains. | `https://raw.githubusercontent.com/NanduBit/Discord-Scam-Links/main/official-domains.json` |
## Usage Example:

<details>
<summary>JavaScript</summary>

```js
async function isBlocked(domain) {
  const response = await fetch(
    'https://raw.githubusercontent.com/NanduBit/Discord-Scam-Links/main/domains.json'
  );

  const data = await response.json();

  return data.domains.some(
    d => d.toLowerCase() === domain.toLowerCase()
  );
}

const result = await isBlocked('1000-rewards.xyz');
console.log(result); // true or false
```

</details>

<details>
<summary>Python</summary>

```py
import requests

def is_blocked(domain):
    url = "https://raw.githubusercontent.com/NanduBit/Discord-Scam-Links/main/domains.json"

    response = requests.get(url)
    data = response.json()

    return any(d.lower() == domain.lower() for d in data["domains"])


result = is_blocked("1000-rewards.xyz")
print(result)  # True or False
```

</details>

## Credits:
- [discord-phishing-links](https://github.com/nikolaischunk/discord-phishing-links)
- [discord-scam-links](https://github.com/BuildBot42/discord-scam-links)
- [SteamNitroPhishingLinks](https://github.com/0x4Hydro/SteamNitroPhishingLinks)
- [scam-links](https://github.com/DevSpen/scam-links)
- [AntiScam scam-link](https://github.com/Discord-AntiScam/scam-links)
- [Phishing Domain API](https://api.hyperphish.com/gimme-domains)
- [pish.sinking.yachts](https://phish.sinking.yachts/docs#/v2/all_domains_v2_all_get)
- [anti-fish](https://anti-fish.bitflow.dev)
- [Discord Phishing URLs](https://github.com/Dogino/Discord-Phishing-URLs)

Huge thanks to these repositories and API's that allow us to maintain such a huge list of domains.
___
<p align="center">
  Curated with ❤️ by <a href="https://nandu.is-a.dev">Nandu</a>
</p>
