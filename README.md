# How to Handle CAPTCHA With Selenium & Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [Handle CAPTCHA with Selenium and Python](#bypass-captcha-with-selenium-and-python)
  * [**Step 1 - Install dependencies**](#step-1---install-dependencies)
  * [**Step 2 - Import libraries**](#step-2---import-libraries)
  * [**Step 3 - Navigate to webpage**](#step-3---navigate-to-webpage)
  * [**Step 4 - Take a screenshot**](#step-4---take-a-screenshot)
- [**Handle CAPTCHA with Web Unblocker**](#bypass-captcha-with-web-unblocker)
  * [**Step 1 - Import libraries**](#step-1---import-libraries)
  * [**Step 2 - Get Web Unblocker credentials**](#step-2---get-web-unblocker-credentials)
  * [**Step 3 - Prepare Web Unblocker**](#step-3---prepare-web-unblocker)
  * [**Step 4 - Fetch content**](#step-4---fetch-content)

In this tutorial, you’ll learn how to handle CAPTCHA tests in Selenium
and Python using
[<u>undetected-chromedriver</u>](https://github.com/ultrafunkamsterdam/undetected-chromedriver)
and [<u>Oxylabs’ Web
Unblocker</u>](https://oxylabs.io/products/web-unblocker?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877). See the
[<u>full blog post</u>](https://oxylabs.io/blog/selenium-bypass-captcha?utm_source=github&utm_medium=referral&utm_content=selenium-handle-captcha&groupid=877)
for more details and tips.

## Handle CAPTCHA with Selenium and Python

The first step is to install Python if you haven't installed it already.
You can download it from the [<u>official
website</u>](https://python.org/download). Download the latest version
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

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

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
