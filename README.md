# Vibium MCP Server - Automation Guide

## Overview

This guide demonstrates how to set up and use the **Vibium MCP Server** for end-to-end automation testing. Vibium MCP is a powerful Model Context Protocol (MCP) server that enables AI agents to automate web interactions with precision and reliability.

---

## Table of Contents

1. [What is Vibium MCP?](#what-is-vibium-mcp)
2. [Installation & Setup](#installation--setup)
3. [Configuration](#configuration)
4. [How Vibium MCP Works](#how-vibium-mcp-works)
5. [SauceDemo E2E Automation Example](#saucedemo-e2e-automation-example)
6. [Selector Hub & Page Navigation](#selector-hub--page-navigation)
7. [Best Practices](#best-practices)

---

## What is Vibium MCP?

**Vibium MCP** is a Model Context Protocol server that acts as a bridge between AI agents and web browsers. It provides:

- **Browser Automation**: Launch, navigate, and interact with web pages
- **Element Interaction**: Click, type, find elements using CSS selectors
- **Screenshots & Snapshots**: Capture visual representations of pages
- **Navigation Control**: Full control over browser navigation and URL management
- **AI-Friendly**: Designed to work seamlessly with AI agents for intelligent automation

### Key Features

- ✅ CSS Selector-based element detection
- ✅ Headless and headed browser modes
- ✅ Screenshot capture functionality
- ✅ Type text into input fields
- ✅ Click buttons and interactive elements
- ✅ Find elements with detailed information

---

## Installation & Setup

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager
- A supported browser (Chrome, Firefox, or Edge)

### Step 1: Clone/Setup Vibium MCP

```bash
# Navigate to your project directory
cd your-project-directory

# Install Vibium MCP package
npm install @vibium/mcp-server
```

### Step 2: Verify Installation

```bash
# Check if Vibium is properly installed
npm list @vibium/mcp-server
```

---

## Configuration

### Adding Vibium MCP to Your Config File

#### Claude Desktop Configuration

Create or update your `claude_desktop_config.json` file:

**Location**: `~/.config/Claude/claude_desktop_config.json` (or `%APPDATA%\Claude\claude_desktop_config.json` on Windows)

```json
{
  "mcpServers": {
    "vibium": {
      "command": "npx",
      "args": ["-y", "vibium"]
    }
  }
}
```

#### VS Code Configuration

Add to your `.vscode/settings.json`:

```json
{
  "mcpServers": {
    "vibium": {
      "command": "npx",
      "args": ["-y", "vibium"]
    }
  }
}
```

#### About the Configuration

- **command**: Uses `npx` to execute Vibium directly without local installation
- **args**: `-y` flag automatically answers yes to prompts, and `vibium` is the package to run
- This configuration downloads and runs the latest Vibium MCP version automatically

---

## How Vibium MCP Works

### Architecture

```
┌─────────────────┐
│   AI Agent      │
│  (Copilot)      │
└────────┬────────┘
         │
         │ (MCP Protocol)
         │
┌────────▼────────┐
│  Vibium MCP     │
│   Server        │
└────────┬────────┘
         │
         │ (Automation Commands)
         │
┌────────▼────────┐
│  Browser        │
│  (Chrome/FF)    │
└─────────────────┘
```

### Command Flow

1. **AI Agent** sends automation request via MCP protocol
2. **Vibium MCP Server** receives and parses the command
3. **Browser Automation** executes the action (navigate, click, type, etc.)
4. **Result** is returned to the AI Agent for next action

### Core Operations

```
1. Launch Browser
   └─ mcp_vibium_browser_launch()

2. Navigate to URL
   └─ mcp_vibium_browser_navigate(url)

3. Find Elements
   └─ mcp_vibium_browser_find(selector)

4. Interact with Elements
   ├─ mcp_vibium_browser_click(selector)
   ├─ mcp_vibium_browser_type(selector, text)
   └─ mcp_vibium_browser_screenshot(filename)

5. Close Session
   └─ mcp_vibium_browser_quit()
```

---

## SauceDemo E2E Automation Example

### Workflow Overview

We automated a complete e-commerce checkout flow on the SauceDemo website:

```
Login → Add Product → View Cart → Checkout → Fill Details → Verify Success
```

### Step-by-Step Implementation

#### 1. **Launch Browser**

```javascript
// Start a new browser session
mcp_vibium_browser_launch()
```

#### 2. **Navigate to SauceDemo**

```javascript
// Navigate to the demo website
mcp_vibium_browser_navigate("https://www.saucedemo.com/")
```

#### 3. **Login with Credentials**

```javascript
// Find username field and enter credentials
mcp_vibium_browser_find("input[id='user-name']")
mcp_vibium_browser_type("input[id='user-name']", "standard_user")

// Find password field
mcp_vibium_browser_find("input[id='password']")
mcp_vibium_browser_type("input[id='password']", "secret_sauce")

// Click login button
mcp_vibium_browser_click("input[id='login-button']")
```

**Demo Credentials Available:**
- Username: `standard_user` | Password: `secret_sauce`
- Username: `locked_out_user` | Password: `secret_sauce`
- Username: `problem_user` | Password: `secret_sauce`

#### 4. **Add Product to Cart**

```javascript
// Find and click the "Add to Cart" button
mcp_vibium_browser_find("button[id='add-to-cart-sauce-labs-backpack']")
mcp_vibium_browser_click("button[id='add-to-cart-sauce-labs-backpack']")
```

#### 5. **Navigate to Cart**

```javascript
// Click the shopping cart icon (shows item count)
mcp_vibium_browser_find("a[class='shopping_cart_link']")
mcp_vibium_browser_click("a[class='shopping_cart_link']")
```

#### 6. **Initiate Checkout**

```javascript
// Click the Checkout button
mcp_vibium_browser_find("button[id='checkout']")
mcp_vibium_browser_click("button[id='checkout']")
```

#### 7. **Fill Billing Information**

```javascript
// Enter First Name
mcp_vibium_browser_type("input[id='first-name']", "John")

// Enter Last Name
mcp_vibium_browser_type("input[id='last-name']", "Doe")

// Enter Postal Code
mcp_vibium_browser_type("input[id='postal-code']", "12345")

// Click Continue button
mcp_vibium_browser_click("input[id='continue']")
```

#### 8. **Complete Checkout**

```javascript
// Click Finish button to complete order
mcp_vibium_browser_click("button[id='finish']")
```

#### 9. **Verify Success Message**

```javascript
// Find and verify success message
mcp_vibium_browser_find("h2[class='complete-header']")
// Returns: "Thank you for your order!"
```

#### 10. **Capture Screenshot**

```javascript
// Take a screenshot of the success page
mcp_vibium_browser_screenshot("success_page.png")
```

### Automation Script Summary

```javascript
// Complete workflow
await browserLaunch();
await navigate("https://www.saucedemo.com/");
await login("standard_user", "secret_sauce");
await addToCart("sauce-labs-backpack");
await goToCart();
await checkout();
await fillBillingDetails("John", "Doe", "12345");
await confirmOrder();
await verifySuccessMessage();
await captureScreenshot("success_page.png");
await quit();
```

---

## Selector Hub & Page Navigation

### What is a Selector?

CSS Selectors are patterns used to select HTML elements. Vibium MCP uses CSS selectors to locate and interact with web elements.

### Selector Types Used in SauceDemo

#### ID Selectors
```css
#user-name              /* Username input field */
#password               /* Password input field */
#login-button           /* Login button */
#first-name             /* First name input */
#last-name              /* Last name input */
#postal-code            /* Postal code input */
#checkout               /* Checkout button */
#finish                 /* Finish button */
#continue               /* Continue button */
```

#### Class Selectors
```css
.shopping_cart_link     /* Shopping cart link */
.inventory_item         /* Product item container */
.complete-header        /* Success message header */
```

#### Attribute Selectors
```css
input[id='user-name']           /* Input by ID attribute */
button[id='checkout']           /* Button by ID */
a[class='shopping_cart_link']   /* Anchor by class */
```

### SauceDemo Page Structure

```
Home Page (Inventory)
├── Header
│   ├── App Logo
│   ├── Menu Button
│   └── Shopping Cart (with badge showing item count)
├── Product List
│   ├── Sauce Labs Backpack
│   │   ├── Product Image
│   │   ├── Product Name
│   │   ├── Price
│   │   ├── Description
│   │   └── "Add to Cart" Button
│   ├── Sauce Labs Bike Light
│   └── [More Products...]
└── Footer

Cart Page
├── Header
├── Cart Items
│   ├── Product Details
│   ├── Quantity
│   └── Price
├── Summary
│   ├── Subtotal
│   ├── Tax
│   └── Total
├── "Checkout" Button
└── "Continue Shopping" Button

Checkout: Your Information
├── First Name Input
├── Last Name Input
├── Postal Code Input
├── "Cancel" Button
└── "Continue" Button

Checkout: Overview
├── Order Summary
│   ├── Product Items
│   ├── Subtotal
│   ├── Tax
│   └── Total
├── "Cancel" Button
└── "Finish" Button

Order Confirmation
├── Success Message
├── Order Details
└── "Back Home" Button
```

### Finding Selectors

**Method 1: Browser DevTools**
```
1. Open browser DevTools (F12)
2. Right-click on element
3. Select "Inspect" or "Inspect Element"
4. Copy the element's ID or class
```

**Method 2: Using Vibium Find Function**
```javascript
// This returns element info including its selector
mcp_vibium_browser_find("button[contains(text(), 'Add to Cart')]")
```

**Method 3: Manual CSS Construction**
```javascript
// Build selectors using common patterns
input[id='field-name']
button[class='button-class']
a[href='/path/to/page']
div[data-testid='test-element']
```

---

## How Vibium MCP Acts in Automation

### Role & Responsibilities

**Vibium MCP Server acts as:**

1. **Translator**: Converts AI commands to browser automation actions
2. **Controller**: Manages browser state and navigation
3. **Communicator**: Reports back element status and page state
4. **Validator**: Ensures elements are ready before interaction

### Request-Response Cycle

```
┌─ Request from AI Agent ──┐
│  "Click the login button" │
└──────────────┬────────────┘
               │
        ┌──────▼──────────────────┐
        │ Vibium MCP Processing   │
        ├──────────────────────────┤
        │ 1. Parse command         │
        │ 2. Find element by CSS   │
        │ 3. Validate readiness    │
        │ 4. Execute action        │
        │ 5. Report result         │
        └──────────┬───────────────┘
                   │
         ┌─────────▼──────────────┐
         │ Response to AI Agent   │
         │ "Element clicked" or   │
         │ "Element not found"    │
         └────────────────────────┘
```

### Intelligent Waiting

Vibium MCP **automatically waits** for:
- Element visibility
- Element stability (no animations)
- Element clickability
- Page readiness

**Example:**
```javascript
// This automatically waits up to 30 seconds
mcp_vibium_browser_click("button[id='submit']")

// Even if the button appears after 2 seconds, it will find it
// No need for manual sleep() or wait() calls
```

### Error Handling

Vibium MCP handles:

```
✅ Element not found          → Throws clear error
✅ Element not clickable      → Waits and retries
✅ Page not loaded           → Waits for readiness
✅ Navigation timeout        → Timeout error with details
✅ Text not visible          → Attempts scroll and retry
```

---

## Best Practices

### 1. **Use Specific Selectors**

```javascript
// ❌ Bad - Too generic
mcp_vibium_browser_click("button")

// ✅ Good - Specific and unique
mcp_vibium_browser_click("button[id='login-button']")
```

### 2. **Always Find Before Interacting**

```javascript
// ✅ Good practice
const element = mcp_vibium_browser_find("input[id='email']")
mcp_vibium_browser_type("input[id='email']", "user@example.com")
```

### 3. **Handle State Between Steps**

```javascript
// Verify page loaded before next interaction
mcp_vibium_browser_find("h1[class='page-title']")
// Now safe to interact with page elements
```

### 4. **Use Meaningful Screenshots**

```javascript
// ✅ Good - Descriptive filename
mcp_vibium_browser_screenshot("login_page.png")
mcp_vibium_browser_screenshot("cart_page_before_checkout.png")
mcp_vibium_browser_screenshot("order_confirmation.png")
```

### 5. **Test Selectors First**

```javascript
// Always verify selector works
try {
    mcp_vibium_browser_find("button[id='target-button']")
    console.log("Selector found!")
} catch (error) {
    console.log("Selector not found, update it")
}
```

### 6. **Logical Step Grouping**

```javascript
// Group related operations together
// Login Section
await typeUsername()
await typePassword()
await clickLogin()

// Shopping Section
await selectProduct()
await addToCart()
await viewCart()

// Checkout Section
await fillBillingInfo()
await submitOrder()
await verifySuccess()
```

---

## Troubleshooting

### Problem: "Element not found"

**Solution:**
1. Verify selector syntax using browser DevTools
2. Check if element is visible on page
3. Wait for page to fully load before finding
4. Use `mcp_vibium_browser_screenshot()` to debug

### Problem: "Element not clickable"

**Solution:**
1. Element might be hidden or off-screen
2. Scroll to make element visible
3. Wait for overlays/modals to close
4. Check z-index conflicts

### Problem: "Navigation timeout"

**Solution:**
1. Check internet connection
2. Verify URL is correct
3. Ensure Vibium MCP server is running
4. Check if page requires authentication

---

## Quick Reference

### Essential Commands

```javascript
// Browser Management
mcp_vibium_browser_launch()              // Start browser
mcp_vibium_browser_navigate(url)         // Go to URL
mcp_vibium_browser_quit()                // Close browser

// Element Operations
mcp_vibium_browser_find(selector)        // Locate element
mcp_vibium_browser_click(selector)       // Click element
mcp_vibium_browser_type(selector, text)  // Type text
mcp_vibium_browser_screenshot(filename)  // Capture screen
```

---

## Resources

- [Official Vibium MCP Setup Guide](https://github.com/VibiumDev/vibium/blob/main/docs/tutorials/claude-code-mcp-setup.md)
- [Vibium GitHub Repository](https://github.com/VibiumDev/vibium)
- [CSS Selectors Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)
- [SauceDemo Website](https://www.saucedemo.com/)
- [Model Context Protocol](https://modelcontextprotocol.io/)

---

## Contributing

For issues or improvements to this automation setup, please:

1. Document the step that failed
2. Provide the selector used
3. Include screenshots
4. Submit a detailed issue report

---

## License

This automation framework is provided as-is for educational and testing purposes.


