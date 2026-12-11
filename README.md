# How to Handle CAPTCHA With Selenium & Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [What is CAPTCHA handling with Selenium?](#what-is-captcha-handling-with-selenium)
- [Handle CAPTCHA with Selenium and Python](#handle-captcha-with-selenium-and-python)
  * [**Step 1 - Install dependencies**](#step-1---install-dependencies)
  * [**Step 2 - Import libraries**](#step-2---import-libraries)
  * [**Step 3 - Navigate to webpage**](#step-3---navigate-to-webpage)
  * [**Step 4 - Take a screenshot**](#step-4---take-a-screenshot)
- [**Handle CAPTCHA with Web Unblocker**](#handle-captcha-with-web-unblocker)
  * [**Step 1 - Import libraries**](#step-1---import-libraries)
  * [**Step 2 - Get Web Unblocker credentials**](#step-2---get-web-unblocker-credentials)
  * [**Step 3 - Prepare Web Unblocker**](#step-3---prepare-web-unblocker)
  * [**Step 4 - Fetch content**](#step-4---fetch-content)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

In this tutorial, you’ll learn how to handle CAPTCHA tests in Selenium
and Python using
[<u>undetected-chromedriver</u>](https://github.com/ultrafunkamsterdam/undetected-chromedriver)
and [<u>Oxylabs’ Web
Unblocker</u>](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877). See the
[<u>full blog post</u>](https://oxylabs.io/blog/selenium-bypass-captcha?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877)
for more details and tips.

## What is CAPTCHA handling with Selenium?

[Selenium](https://www.selenium.dev/) drives a real browser from Python. CAPTCHA handling
here means two related things: presenting a browser environment that does not read as automated,
so a challenge is served less often, and having a route that still works when one appears.

The first half of this guide uses `undetected-chromedriver`, a drop-in ChromeDriver
replacement that adjusts the browser parameters Selenium would otherwise expose. The second
half uses [Oxylabs' Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877), where request handling is managed for you and your
script receives the finished HTML. Neither approach solves a challenge
presented to a human user; the aim is reliable access to public pages.

## Handle CAPTCHA with Selenium and Python

The first step is to install Python if you haven't installed it already.
You can download it from the [<u>official
website</u>](https://www.python.org/downloads/). Download the latest version
or a version greater than 3.6; otherwise, undetected-chromedriver won’t
work properly.

### Step 1 - Install dependencies

Install the **undetected-chromedriver** and **requests** module. You can use the
`pip` command given below:

```bash
pip install undetected-chromedriver requests
```

### Step 2 - Import libraries

Now that you’ve installed undetected-chromedriver, you can import it as
shown below:

```python
import undetected_chromedriver as webdriver

chrome_options = webdriver.ChromeOptions()
chrome_options.add_argument("--headless")
chrome_options.add_argument("--use_subprocess")

browser = webdriver.Chrome(options=chrome_options)
```

Notice, you’ve also created a `browser` instance. This will open a
Chrome window in the background in `headless` mode.

### Step 3 - Navigate to webpage

Use the `browser` instance to navigate to your target website. For
this tutorial, let’s use
[<u>https://sandbox.oxylabs.io/products</u>](https://sandbox.oxylabs.io/products)
as the target.

```python
browser.get("https://sandbox.oxylabs.io/products")
```

### Step 4 - Take a screenshot

Take a screenshot to verify the page is loaded properly without showing
any CAPTCHA or bot protection screen. You can use the
`save_screenshot` method of Selenium.

```python
browser.save_screenshot("screenshot.png")
```

Your screenshot might vary slightly due to screen size, but it’ll look
similar to the one given below:

![Screenshot](images/screenshot.png)

The page has loaded properly without showing any CAPTCHA and the
undetected-chromedriver has rendered the Javascript files.

## Handle CAPTCHA with Web Unblocker

To perform large-scale web scraping while handling CAPTCHA, you’ll need
a strong tool. [<u>Web
Unblocker</u>](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877), an AI–powered
proxy solution for handling IP blocks and CAPTCHAs, will automatically
rotate proxies for you, so you don’t have to worry about manually
managing a list of proxies for your bots.

### Step 1 - Import libraries

Let’s use the `requests` module to set up Web Unblocker.

```python
import requests
```

### Step 2 - Get Web Unblocker credentials

[<u>Create an account</u>](https://dashboard.oxylabs.io/en/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877) to get the Web Unblocker credentials.


### Step 3 - Prepare Web Unblocker

Web Unblocker’s host and port are `unblock.oxylabs.io` and `60000`
respectively. Additionally, don’t forget to replace the `USERNAME` and
`PASSWORD` with the correct credentials.

```python
proxy = 'http://{}:{}@unblock.oxylabs.io:60000'.format("USERNAME", "PASSWORD")

proxies = {
    'http': proxy,
    'https': proxy
}
```

If you get any authentication-related errors in the later steps, don’t
forget to check the Web Unblocker response codes
[<u>here</u>](https://developers.oxylabs.io/advanced-proxy-solutions/web-unblocker/response-codes?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877).

### Step 4 - Fetch content

Now, you can use the `proxies` dict you created with the `get`
method of the `requests` module. Web Unblocker also requires you to
pass an extra parameter, `verify=False`, to the get method.

```python
page = "https://sandbox.oxylabs.io/products"
response = requests.get(page, proxies=proxies, verify=False)

print(response.status_code)
content = response.content
```

You should see the status code `200` if everything works as expected.
The content of the page will be stored in the `content` object, which
you can process later with HTML Parser libraries such as [<u>Beautiful
Soup</u>](https://www.crummy.com/software/BeautifulSoup/bs4/doc/) or
parse using the [<u>Custom
Parser</u>](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877).
Web Unblocker also renders JavaScript for you, so you can use this
method for dynamic websites as well.

## Practical use cases

| Use case | What it covers |
| --- | --- |
| Rendered page collection | Pages that need JavaScript to run before their content exists |
| Screenshot capture | A visual record of what the browser received, used to check the result |
| Managed browser environment | `undetected-chromedriver`, and what it changes about a Selenium session |
| Managed request handling | Web Unblocker, where access handling is the service's job rather than your script's |
| Dynamic site access | JavaScript rendering performed for you, so the response is the finished page |
| Comparing the two approaches | The same target fetched both ways, so the trade-off is visible |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-unblocker/pricing?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What does `undetected-chromedriver` change?

It patches the ChromeDriver binary and the launch flags so the browser profile matches an ordinary Chrome session more closely. It is a drop-in replacement for `webdriver.Chrome`, so the rest of your Selenium code is unchanged.

### When should I use Web Unblocker instead?

When you would rather not maintain the browser layer at all. Web Unblocker takes a URL and returns rendered HTML, handling proxy selection, browser parameters and retries itself. See its [documentation](https://developers.oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877).

### Why is `verify=False` in the Web Unblocker example?

Web Unblocker terminates TLS and presents its own certificate. The example skips verification to keep it short; in production, install the Oxylabs certificate and leave verification enabled.

### Can I parse the result without Beautiful Soup?

Yes. The response is ordinary HTML, so any parser works — or use the [Custom Parser](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877) to have the parsing done server-side.

## Learn more

- [Web Unblocker](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877) and its [documentation](https://developers.oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877)
- [Handling CAPTCHA with Playwright](https://github.com/oxylabs/playwright-captcha) — the same guide for Playwright
- [Web scraping with Selenium](https://github.com/oxylabs/Web-Scraping-With-Selenium)
- [Pricing](https://oxylabs.io/products/web-unblocker/pricing?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877)
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
