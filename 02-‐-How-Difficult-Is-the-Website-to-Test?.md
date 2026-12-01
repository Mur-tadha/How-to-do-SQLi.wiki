
# Step A: Understand How Long Will Testing the Website Take.

The first step is to understand how much time it would take for you to test for SQLi.

In this step, you need to understand the website, how it was created, how it works, and if it's even worth spending time on it. A website built with modern frameworks, with no special search bars for example, or with strong WAF protection may not be easy to test for SQLi.

For that, we use Wappalyzer, which is a browser extension used to learn more about a website.

The first step is to install Wappalyzer as an extension. There are a lot of resources online on how to do that.

Once you install Wappalyzer, you will find a lot of different information, some of these info are:

## 1-Open-Source CMS (HIGH ATTACK SURFACE)

A Content Management System (CMS) is software that lets people build and manage websites without coding everything. Such as WordPress.

**Examples:**
* Drupal (7, 8, 9, 10)
* WordPress

**Why they are important:**
* Large install base = common security issues
* Plugins/modules = larger attack surface
* Extensions are one of the major source of vulnerabilities

---

## HIGH SECURITY RISK EXAMPLES

### Drupal 7 = HIGH RISK

### WordPress

One of the most common CMS platforms in the world<br>
Main weaknesses = plugins/themes

**What makes WordPress a security concern:**
* Outdated plugins
* File upload features
* Admin panels
* XML-RPC enabled

### Magento / WooCommerce

* Complicated e-commerce logic
* Payment processes
* API endpoints

---

## LOWER SECURITY RISK EXAMPLES

### Shopify / Wix

* Fully hosted SaaS
* Limited server access
* Limited direct backend exposure

**Why they are harder to test:**<br>
You are working inside a restricted environment.<br>
You don't have direct access to the backend.


