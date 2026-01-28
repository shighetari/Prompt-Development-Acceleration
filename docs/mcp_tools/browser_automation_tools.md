# Browser Automation Tools

I use these tools for web testing, automation, and interaction with web pages. They're perfect for testing web applications, automating form submissions, and capturing screenshots for documentation.

## Navigation Tools

### `mcp_microsoft_pla_browser_navigate`

**What it does:** Navigates to a specific URL in the browser

**When I use it:**
- Opening web applications for testing
- Accessing documentation websites
- Testing website functionality
- Capturing page state for analysis

**Example usage:**
```python
# Navigate to a website for testing
mcp_microsoft_pla_browser_navigate(
    url="https://example.com"
)

# Open specific application page
mcp_microsoft_pla_browser_navigate(
    url="https://app.example.com/dashboard"
)

# Test documentation site
mcp_microsoft_pla_browser_navigate(
    url="https://docs.example.com/api-reference"
)
```

### `mcp_microsoft_pla_browser_navigate_back`

**What it does:** Goes back to the previous page in browser history

**When I use it:**
- Testing navigation flows
- Returning to previous search results
- Following breadcrumb navigation
- Testing back button functionality

## Page Interaction Tools

### `mcp_microsoft_pla_browser_click`

**What it does:** Clicks on web page elements

**When I use it:**
- Testing button functionality
- Navigating through menus
- Submitting forms
- Following links

**Interaction options:**
- Single click (default)
- Double click
- Right click
- With modifier keys (Ctrl, Alt, Shift)

**Example usage:**
```python
# Click a button
mcp_microsoft_pla_browser_click(
    element="Submit button",
    ref="button_submit_123"
)

# Double click for drag operations
mcp_microsoft_pla_browser_click(
    element="File upload area",
    ref="upload_area_456",
    doubleClick=True
)

# Right click for context menu
mcp_microsoft_pla_browser_click(
    element="Image element",
    ref="image_789",
    button="right"
)
```

### `mcp_microsoft_pla_browser_fill_form`

**What it does:** Fills multiple form fields at once

**When I use it:**
- Testing form submissions
- Automated data entry
- User registration testing
- Search form automation

**Field types I work with:**
- Text boxes
- Checkboxes
- Radio buttons
- Dropdown menus
- Sliders

**Example usage:**
```python
# Fill a registration form
mcp_microsoft_pla_browser_fill_form(
    fields=[
        {
            "name": "First Name",
            "type": "textbox",
            "ref": "first_name_123",
            "value": "John"
        },
        {
            "name": "Last Name", 
            "type": "textbox",
            "ref": "last_name_456",
            "value": "Doe"
        },
        {
            "name": "Email",
            "type": "textbox", 
            "ref": "email_789",
            "value": "john.doe@example.com"
        },
        {
            "name": "Terms Agreement",
            "type": "checkbox",
            "ref": "terms_checkbox_101",
            "value": "true"
        }
    ]
)
```

### `mcp_microsoft_pla_browser_type`

**What it does:** Types text into editable elements

**When I use it:**
- Text input testing
- Search field automation
- Comment and message entry
- Dynamic content testing

**Options I use:**
- Type normally (fast)
- Type slowly (character by character)
- Submit after typing (press Enter)

### `mcp_microsoft_pla_browser_select_option`

**What it does:** Selects options in dropdown menus

**When I use it:**
- Testing dropdown functionality
- Form automation with selections
- Filter and search testing
- Configuration setting changes

## Advanced Interaction Tools

### `mcp_microsoft_pla_browser_hover`

**What it does:** Hovers over page elements

**When I use it:**
- Testing hover effects
- Revealing hidden menus
- Tooltip display testing
- Navigation menu testing

### `mcp_microsoft_pla_browser_drag`

**What it does:** Performs drag and drop operations

**When I use it:**
- File upload testing
- Reordering list items
- Drag and drop interface testing
- Canvas and drawing applications

### `mcp_microsoft_pla_browser_press_key`

**What it does:** Presses keyboard keys

**When I use it:**
- Keyboard navigation testing
- Shortcut key testing
- Form submission with Enter
- Special key combinations

## Monitoring and Analysis Tools

### `mcp_microsoft_pla_browser_console_messages`

**What it does:** Retrieves console messages from the page

**When I use it:**
- JavaScript error detection
- Debugging web applications
- Performance monitoring
- API call verification

**Types of messages I check:**
- JavaScript errors
- Network request failures
- Console.log outputs
- Warning messages

### `mcp_microsoft_pla_browser_network_requests`

**What it does:** Lists all network requests made by the page

**When I use it:**
- API testing and verification
- Performance analysis
- Resource loading monitoring
- Understanding application behavior

### `mcp_microsoft_pla_browser_evaluate`

**What it does:** Evaluates JavaScript expressions on the page

**When I use it:**
- Dynamic content checking
- Page state verification
- Custom test logic implementation
- Element state analysis

## Screenshot and Visual Tools

### `mcp_microsoft_pla_browser_take_screenshot`

**What it does:** Captures screenshots of web pages

**When I use it:**
- Visual regression testing
- Documentation generation
- Bug report illustrations
- UI verification

**Screenshot options:**
- Viewport screenshot (default)
- Full page screenshot
- Element-specific screenshot
- Different image formats (PNG, JPEG)

### `mcp_microsoft_pla_browser_snapshot`

**What it does:** Captures accessibility snapshot of the current page

**When I use it:**
- Accessibility testing
- Page structure analysis
- Element identification
- Screen reader compatibility testing

## Browser Management Tools

### `mcp_microsoft_pla_browser_tabs`

**What it does:** Manages browser tabs

**When I use it:**
- Testing multi-tab applications
- Opening new pages for testing
- Closing unnecessary tabs
- Switching between tab contexts

**Operations available:**
- List all tabs
- Create new tab
- Close specific tab
- Select specific tab

### `mcp_microsoft_pla_browser_resize`

**What it does:** Resizes the browser window

**When I use it:**
- Responsive design testing
- Different viewport testing
- Mobile simulation
- Layout verification

### `mcp_microsoft_pla_browser_close`

**What it does:** Closes the current browser page

**When I use it:**
- Cleaning up test sessions
- Ending automation workflows
- Memory management
- Test isolation

## Common Testing Workflows

### Web Application Testing
```python
# 1. Navigate to application
mcp_microsoft_pla_browser_navigate(
    url="https://myapp.example.com"
)

# 2. Take initial screenshot
mcp_microsoft_pla_browser_take_screenshot(
    filename="initial_page.png"
)

# 3. Fill login form
mcp_microsoft_pla_browser_fill_form(
    fields=[
        {
            "name": "Username",
            "type": "textbox",
            "ref": "username_field",
            "value": "testuser"
        },
        {
            "name": "Password",
            "type": "textbox", 
            "ref": "password_field",
            "value": "testpass123"
        }
    ]
)

# 4. Click login button
mcp_microsoft_pla_browser_click(
    element="Login button",
    ref="login_button_123"
)

# 5. Check for errors
mcp_microsoft_pla_browser_console_messages(
    onlyErrors=True
)
```

### Form Testing Workflow
```python
# 1. Navigate to form page
mcp_microsoft_pla_browser_navigate(
    url="https://form.example.com/contact"
)

# 2. Fill all form fields
mcp_microsoft_pla_browser_fill_form(
    fields=[
        {
            "name": "Name",
            "type": "textbox",
            "ref": "name_input",
            "value": "Test User"
        },
        {
            "name": "Email",
            "type": "textbox",
            "ref": "email_input", 
            "value": "test@example.com"
        },
        {
            "name": "Message",
            "type": "textbox",
            "ref": "message_input",
            "value": "This is a test message"
        }
    ]
)

# 3. Submit form
mcp_microsoft_pla_browser_click(
    element="Submit button",
    ref="submit_button"
)

# 4. Verify submission
mcp_microsoft_pla_browser_wait_for(
    text="Thank you for your message"
)
```

## Best Practices I Follow

### Testing Strategy
1. **Start with simple interactions** before complex workflows
2. **Test both positive and negative cases**
3. **Verify page state** after each interaction
4. **Capture screenshots** for documentation and debugging
5. **Check console messages** for JavaScript errors

### Element Identification
1. **Use descriptive element names** for easy identification
2. **Test with unique element references** to avoid conflicts
3. **Wait for page loading** before attempting interactions
4. **Handle dynamic content** with appropriate delays

### Error Handling
1. **Check console messages** for JavaScript errors
2. **Verify network requests** for API-related issues
3. **Take screenshots** for visual debugging
4. **Test with different browser states** (cleared cache, etc.)

---

**My Personal Notes:**

- Browser automation is incredibly useful for testing web applications
- Screenshots are invaluable for documentation and debugging
- Console messages help identify JavaScript issues quickly
- I use these tools extensively for both testing and documentation

**Last updated:** November 4, 2025
