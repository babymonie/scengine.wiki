```
scengine script.se
```

✅ Output:

```json
{
  "quotes": [
    {
      "text": "The greatest glory in living...",
      "author": "Nelson Mandela",
      "tags": ["life", "inspiration"]
    }
  ]
}
```

---

# 📄 **4. Engines & Plugins**  

```md
# 🔌 Engines & Plugins

Scengine allows custom **scraping engines and transformation plugins**.

## 📜 Example: Custom Engine
Register a **custom Puppeteer-based engine**:
```js
const { registerPlugin } = require("scengine");

registerPlugin({
  engines: {
    myPuppeteer: async (url, config, processPage) => {
      const puppeteer = require("puppeteer");
      const browser = await puppeteer.launch();
      const page = await browser.newPage();
      await page.goto(url);
      const html = await page.content();
      await browser.close();
      return processPage(html);
    }
  }
});
Now you can use it:
```
https://example.com | engine=myPuppeteer {
  title = .title | trim
}
```