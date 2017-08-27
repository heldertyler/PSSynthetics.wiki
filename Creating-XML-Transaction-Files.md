# How to Create XML Transaction Files

### Base XML Format

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?> 
<Transaction>
	<Meta>
		<transaction_name></transaction_name>
		<transaction_version></transaction_version>
		<last_modified></last_modified>
		<created_by></created_by>
	</Meta>
	<Configuration>
		<internetExplorerSettings>
			<enable_ui>true</enable_ui> <!--true or false-->
			<enable_full_screen>true</enable_full_screen> <!--true or false-->
			<enable_address_bar>true</enable_address_bar> <!--true or false-->
		</internetExplorerSettings>
		<Step>
		</Step>
	</Configuration>
</Transaction> 
```

* The Meta child node is used to add information related the transaction file itself
* The "internetExplorerSettings" section are settings that affect the way the internet explorer UI is displayed upon starting a transaction
* The "step" section is where you add what you want each step to do. There must be 1 step for every action you wish to perform


### XML Step Configuration

This module is still in its infancy so I am sure there are still some actions that currently can't be performed. Most browser actions and some interacting with web page actions are available for use which should allow you to perform most transactions. There is still functionality that need to be added but that will be done over time. The basic subchilds of a step are the following:

1. Step number is used to make the xml file easier to read and is used in the object that is outputted at the end
2. Action is what "action" you want to perform in the web browser
3. Description is used to briefly describe what this step is doing, like step number this information is also included in the results

```
<Step>
	<stepNumber></stepNumber>
	<action>back</action>
	<description>Go Back One Page</description>
</Step>
```
The "back" step is used for going back to the previous page.

```
<Step>
	<stepNumber></stepNumber>
	<action>forward</action>
	<description>Go Forward One Page</description>
</Step>
```

The forward step is used to go forward one page. This step does nothing if there isn't a page forward in history.

```
<Step>
	<stepNumber></stepNumber>
	<action>Refresh</action>
	<description>Refresh Web Page</description>
</Step>
```

The "refresh" step is used to refresh the web page.

```
<Step>
	<stepNumber></stepNumber>
	<action>get_location_name</action>
	<description>Gets the Webpage Name of Current Page</description>
</Step>
```
The "get_location_name" step is used to get the title of the current web page

```
<Step>
	<stepNumber></stepNumber>
	<action>get_location_url</action>
	<description>Gets URL from Address Bar on Current Page</description>
</Step>
```
The "get_location_url" step is used to get the URL that is currently in the URL bar.

```
<Step>
	<stepNumber></stepNumber>
	<action>get_cookie</action>
	<description>Get cookies used on page</description>
</Step>
```
The "get_cookie" step is used to get any cookies for the page you are on. Useful if you need to see what session key an application assigns you during the transaction.

```
<Step>
	<stepNumber></stepNumber>
	<action>set_cookie</action>
	<value></value>
	<description>Add a value into cookie</description>
</Step>
```
The "set_cookie" step is used to add a custom cookie value into the cookie for the current page.

```
<Step>
	<stepNumber></stepNumber>
	<action>get_page_title</action>
	<description>Get the internet explorer tab tile for current page</description>
</Step>
```
The "get_page_tile" is used to get the title of the tab for the current web page.

```
<Step>
	<stepNumber></stepNumber>
	<action>set_page_title</action>
	<value></value>
	<description>Allows you to set a new page title for current page</description>
</Step>
```
The "set_page_title" allows you to set a custom title for the current page.

```
<Step>
	<stepNumber></stepNumber>
	<action>navigate</action>
	<url></url>
	<description>Navigate to what ever URL is provided</description>
</Step>
```
The "navigate" step is used to tell the browser which URL you would like the browser to navigate to.

```
<Step>
	<stepNumber></stepNumber>
	<action>validate_text</action>
	<value></value>
	<description>Validate that what ever provided string is on the page</description>
</Step>
```
The "validate_text" step is used for validating if a given string of text exists on the current page. Useful for validate that you are on the correct page and if a specific action completed successfully. 

```
<Step>
	<stepNumber></stepNumber>
	<action>click_element_by_tag_name</action>
	<tag></tag>
	<id></id>
	<description>Perform the click method on specified tag</description>
</Step>
```
The "click_element_by_tag_name" is used to perform the "click" method on the specified element within a given tag.

```
<Step>
	<stepNumber></stepNumber>
	<action>click_element_by_id</action>
	<element></element>
	<description>Perform the click method on specified element id</description>
</Step>
```
The "click_element_by_id" step is used to perform the "click" method on the specified element id.

```
<Step>
	<stepNumber></stepNumber>
	<action>set_element_by_id</action>
	<element></element>
	<value></value>
	<description>Set value on element id, used for filling forms</description>
</Step>
```
The "set_element_by_id" is used to set a value for a given element id. This step is useful for filling forms or search bars on web pages.

```
<Step>
	<stepNumber></stepNumber>
	<action>set_element_by_tag_name</action>
	<tag></tag>
	<id></id>
	<value></value>
	<description>Set value on tag, used for filling forms</description>
</Step>
```
The "set_element_by_tag_name" step is used for setting the value on a given element within a tag. This step is useful for filling forms or search bars on web pages.