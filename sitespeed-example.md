home.js
================================
const {
  getAttribute,
  resizeBrowser,
  keyboardStrike,
  getQueryParameterValue
} = require('sitespeed-utils');

// eslint-disable-next-line func-names
module.exports = async function (context, commands) {
  // Navigate to a URL, but do not measure the URL
  await commands.navigate('http://localhost:3000/login');

try {
    // Start the measurement and give it the alias NX Home
    // The alias will be used when the metrics is sent to
    // Graphite/InfluxDB
    await commands.measure.start('NX Home');
    // Find the submit button and click it and wait for the
    // page complete check to finish on the next loaded URL
    await commands.click.byXpathAndWait("//button[@type='submit']");
    await resizeBrowser(context, commands, { height: 800, width: 600, x: 100, y: 300 });
    await commands.click.byXpath("//button[@aria-label='Search']");
    await commands.addText.byXpath('test', "//button[@aria-label='Search']/parent::div/preceding-sibling::div//input");
    await keyboardStrike(context, commands, 'ENTER');
    await commands.wait.byTime(2000);
    await getQueryParameterValue(context, commands, 'term');
    await getAttribute(context, commands, "//input[@aria-label='Search']", 'value');
    await resizeBrowser(context, commands, { height: 1920, width: 1080 });
    // Stop and collect the metrics
    return commands.measure.stop();
  } catch (e) {
    // We try/catch so we will catch if the the input fields can't be found
    // The error is automatically logged in Browsertime an rethrown here
    // We could have an alternative flow ...
    // else we can just let it cascade since it caught later on and reported in
    // the HTML
    await context.log.error(e);
  }
};
================================
sitespeed-utils

const http = require('http');
const https = require('https');
const { Hogan } = require('@cvent/hogan-client');
const { existsSync, readFileSync, appendFileSync } = require('fs');
const yaml = require('js-yaml');
const fs = require('fs');
const path = require('path');

const maxWaitTime = 60000;

/**
 * Calculates the amount of time before an element is found on a page.
 * Useful for timing elements hidden by spinners
 * @param {Object} context - Sitespeed context variable
 * @param {Object} commands - Sitespeed commands variable
 * @param {String} xpath - xpath of element
 * @param {Number} waitTime - maximum time in ms to wait for element to exist
 * @returns {Number} amount of time in ms before element was found
 */
module.exports.calculateWaitTime = async (context, commands, xpath, waitTime) => {
  const start = Date.now();
  await commands.wait.byXpath(xpath, waitTime || global.maxWaitTime || maxWaitTime);
  const end = Date.now() - start;
  await context.log.info(`${xpath} found in ${end} ms`);

  return end;
};

/**
 * Gets status of a checkbox
 * @param {Object} context - Sitespeed context variable
 * @param {Object} commands - Sitespeed commands variable
 * @param {String} xpath - xpath of element
 * @returns {Boolean} returns true if checkbox is checked, false if not
 */
module.exports.isCheckedByXpath = async (context, commands, xpath) => {
  const isChecked = await commands.js.run(
    `return document.evaluate(${JSON.stringify(
      xpath
    )}, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue.checked;`
  );
  await context.log.info(`${JSON.stringify(xpath)} checked: ${isChecked}`);
  return isChecked;
};

/**
 * Scrolls element located by xpath into view
 * @param {Object} context - Sitespeed context variable
 * @param {Object} commands - Sitespeed commands variable
 * @param {String} xpath - xpath of element
 */
module.exports.scrollToElementByXpath = async (context, commands, xpath) => {
  await context.log.info(`Scrolling to: ${xpath}`);
  await commands.wait.byXpath(xpath);
  await commands.js.run(
    `return document.evaluate(${JSON.stringify(
      xpath
    )}, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue.scrollIntoView();`
  );
};

/**
 * Selects option from a dropdown via xpath
 * @param {Object} context - Sitespeed context variable
 * @param {Object} _commands - Sitespeed commands variable
 * @param {String} xpath - xpath of element
 */
module.exports.selectDropdownOption = async (context, _commands, xpath) => {
  await context.log.info(`Selecting id: ${xpath}`);
  const webdriver = context.selenium.webdriver;
  const driver = context.selenium.driver;
  // need to use selenium for this select element
  await driver.findElement(webdriver.By.xpath(xpath)).click();
};

/**
 * Gets an attribute value for a given element
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {string} locator - locator of element to get property from
 * @param {string} attributeName - name of attribute to get
 * @param {object} [options]
 * @property {string} options.locatorType - type of locator used to find element
 * @property {number} options.timeout - maximum amount ms to wait to find an element
 * @returns {string} value of attribute
 */
module.exports.getAttribute = async (context, commands, locator, attributeName, options = {}) => {
  const locatorType = options.locatorType || 'xpath';
  const timeout = options.timeout || global.maxWaitTime || maxWaitTime;
  await context.log.debug(`Getting attribute ${attributeName} for ${locatorType}: ${locator}`);
  const webdriver = context.selenium.webdriver;
  const driver = context.selenium.driver;
  const until = webdriver.until;
  const By = webdriver.By;

  let attributeValue;
  try {
    await driver.wait(until.elementLocated(By[locatorType](locator)), timeout);
    attributeValue = await driver.findElement(webdriver.By[locatorType](locator)).getAttribute(attributeName);
  } catch (e) {
    await commands.error(e);
  }
  return attributeValue;
};

/**
 * Gets a property value for a given element
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {string} locator - locator of element to get property from
 * @param {string} propertyName - name of property to get
 * @param {object} [options]
 * @property {string} options.locatorType - type of locator used to find element
 * @property {number} options.timeout - maximum amount ms to wait to find an element
 *  @returns {string} value of property
 */
module.exports.getProperty = async (context, commands, locator, propertyName, options = {}) => {
  const locatorType = options.locatorType || 'xpath';
  const timeout = options.timeout || global.maxWaitTime || maxWaitTime;
  await context.log.debug(`Getting property ${propertyName} for ${locatorType}: ${locator}`);
  const webdriver = context.selenium.webdriver;
  const until = webdriver.until;
  const By = webdriver.By;
  const driver = context.selenium.driver;

  let element;
  let propertyValue;
  try {
    await driver.wait(until.elementLocated(By[locatorType](locator)), timeout);
    element = await driver.findElement(By[locatorType](locator));
  } catch (e) {
    context.log.error(`Error finding element for ${locatorType}: ${locator}`);
    commands.error(e);
    return;
  }
  try {
    switch (propertyName.toLowerCase()) {
      case 'gettext':
      case 'text':
        propertyValue = element.getText();
        break;
      case 'gettagname':
      case 'tagname':
        propertyValue = element.getTagName();
        break;
      case 'getrect':
      case 'rect':
        propertyValue = element.getRect();
        break;
      case 'getid':
      case 'id':
        propertyValue = element.getId();
        break;
      case 'isdisplayed':
      case 'displayed':
        propertyValue = element.isDisplayed();
        break;
      case 'isenabled':
      case 'enabled':
        propertyValue = element.isEnabled();
        break;
      case 'isselected':
      case 'selected':
        propertyValue = element.isSelected();
        break;
      default:
        context.log.error(`Unsupported property chosen: ${propertyName}`);
    }
  } catch (e) {
    await commands.error(e);
  }
  return propertyValue;
};

/**
 * Double clicks the given element
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {string} locator - locator of element to right click
 * @param [options]
 * @property {string} options.locatorType - type of locator used to find element
 * @property {number} options.timeout - maximum amount ms to wait to find an element
 */
module.exports.doubleClick = async (context, commands, locator, options = {}) => {
  const locatorType = options.locatorType || 'xpath';
  const timeout = options.timeout || global.maxWaitTime || maxWaitTime;
  context.log.debug(`Double clicking: ${locatorType}: ${locator}`);
  const webdriver = context.selenium.webdriver;
  const driver = context.selenium.driver;
  const actions = driver.actions({ bridge: true });
  const until = webdriver.until;
  const By = webdriver.By;
  let element;
  try {
    await driver.wait(until.elementLocated(By[locatorType](locator)), timeout);
    element = await driver.findElement(webdriver.By[locatorType](locator));
  } catch (e) {
    context.log.error(`Error finding element for ${locatorType}: ${locator}`);
    commands.error(e);
    return;
  }
  try {
    await actions.doubleClick(element).perform();
  } catch (e) {
    context.log.error(e);
    commands.error(e);
  }
};

/**
 * Right clicks the given element
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {string} locator - locator of element to right click
 * @param [options]
 * @property {string} options.locatorType - type of locator used to find element
 * @property {number} options.timeout - maximum amount ms to wait to find an element
 */
module.exports.rightClick = async (context, commands, locator, options = {}) => {
  const locatorType = options.locatorType || 'xpath';
  const timeout = options.timeout || global.maxWaitTime || maxWaitTime;
  context.log.debug(`Right clicking: ${locatorType}: ${locator}`);
  const webdriver = context.selenium.webdriver;
  const driver = context.selenium.driver;
  const until = webdriver.until;
  const By = webdriver.By;
  const actions = driver.actions();
  let element;

  try {
    await driver.wait(until.elementLocated(By[locatorType](locator)), timeout);
    element = await driver.findElement(webdriver.By[locatorType](locator));
  } catch (e) {
    context.log.error(`Error finding element for ${locatorType}: ${locator}`);
    commands.error(e);
    return;
  }
  try {
    await actions.contextClick(element).perform();
  } catch (e) {
    context.log.error(e);
    commands.error(e);
  }
};

/**
 * Resizes the browser to given size and location
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {object} rect - object containing the resize properties
 * @property {string} rect.height - height of browser
 * @property {string} rect.width - width of browser
 * @property {string} rect.x - x position of browser
 * @property {string} rect.y - y position of browser
 */
module.exports.resizeBrowser = async (context, commands, rect) => {
  await context.log.debug(`Resizing browser using: ${JSON.stringify(rect)}`);
  const driver = context.selenium.driver;

  try {
    await driver.manage().window().setRect(rect);
  } catch (e) {
    context.log.error(`Error resizing browser`);
    commands.error(e);
  }
};

/**
 * Sends given key to browser e.g. DELETE, BACK_SPACE, etc
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {string} key - keyboard key to send
 */
module.exports.keyboardStrike = async (context, commands, key) => {
  const driver = context.selenium.driver;
  const Keys = context.selenium.webdriver.Key;
  const actions = driver.actions({ bridge: true });
  let pressKey;

  switch (key.toUpperCase()) {
    case 'BACKSPACE':
      pressKey = Keys.BACK_SPACE;
      break;
    case 'PAGEUP':
      pressKey = Keys.PAGE_UP;
      break;
    case 'PAGEDOWN':
      pressKey = Keys.PAGE_DOWN;
      break;
    case 'ARROWLEFT':
      pressKey = Keys.ARROW_LEFT;
      break;
    case 'ARROWRIGHT':
      pressKey = Keys.ARROW_RIGHT;
      break;
    case 'ARROWUP':
      pressKey = Keys.ARROW_UP;
      break;
    case 'ARROWDOWN':
      pressKey = Keys.ARROW_DOWN;
      break;
    default:
      pressKey = Keys[key.toUpperCase()];
  }
  try {
    if (pressKey) {
      context.log.debug(`Keyboard striking: ${key}`);
      await actions.sendKeys(pressKey).perform();
    } else {
      context.log.error(`Unsupported key chosen: ${key}`);
    }
  } catch (e) {
    context.log.error(`Error striking key: ${key}`);
    commands.error(e);
  }
};

/**
 * Drags the source element and drops on the destination element
 * @param {object} context - Sitespeed context variable
 * @param {object} commands - Sitespeed commands variable
 * @param {string } source - locator of the source element to be dragged
 * @param {string} destination - locator of destination element where drop will occur
 * @param {object} [options]
 * @property {boolean} options.useHtml5 - when true, simulates html5 drag and drop events, when false, attempts to drag and drop using click and move
 * @property {string} options.sourceLocatorType - locatorType of source element
 * @property {string} options.destinationLocatorType - locatorType of destination element
 * @property {string} options.locatorType - locatorType of both source and destination element
 * @property {number} options.timeout - maximum amount ms to wait to find an element
 */
module.exports.dragAndDrop = async (context, commands, source, destination, options = { useHtml5: true }) => {
  const useHtml5 = options.useHtml5 || true;
  const timeout = options.timeout || global.maxWaitTime || maxWaitTime;
  const sourceLocatorType = options.sourceLocatorType || options.locatorType || 'xpath';
  const destinationLocatorType = options.destinationLocatorType || options.locatorType || 'xpath';

  await context.log.debug(`Dragging element: ${source} and dropping on ${destination}`);
  const webdriver = context.selenium.webdriver;
  const driver = context.selenium.driver;
  const actions = driver.actions({ bridge: true });
  const until = webdriver.until;
  const By = webdriver.By;
  let sourceElement;
  let destinationElement;

  try {
    await driver.wait(until.elementLocated(By[sourceLocatorType](source)), timeout);
    sourceElement = await driver.findElement(webdriver.By[sourceLocatorType](source));
  } catch (e) {
    context.log.error(`Could not find element for ${sourceLocatorType}: ${source} - exiting`);
    commands.error(e);
    return;
  }
  try {
    await driver.wait(until.elementLocated(By[destinationLocatorType](destination)), timeout);
    destinationElement = await driver.findElement(webdriver.By[destinationLocatorType](destination));
  } catch (e) {
    context.log.error(`Could not find element for ${destinationLocatorType}: ${destination} - exiting`);
    commands.error(e);
    return;
  }
  try {
    if (useHtml5) {
      const { simulateHTML5DragAndDrop } = require('./drag-and-drop');
      const sourceLocation = await sourceElement.getRect();
      const destinationLocation = await destinationElement.getRect();
      let dragFromX = Math.floor(sourceLocation.x + sourceLocation.width / 2);
      let dragFromY = Math.floor(sourceLocation.y + sourceLocation.height / 2);
      let dragToX = Math.floor(sourceLocation.x + destinationLocation.width / 2);
      let dragToY = Math.floor(sourceLocation.y + destinationLocation.height / 2);

      driver.executeScript(
        simulateHTML5DragAndDrop,
        sourceElement,
        destinationElement,
        dragFromX,
        dragFromY,
        dragToX,
        dragToY
      );
    } else {
      await actions.dragAndDrop(sourceElement, destinationElement).perform();
    }
  } catch (e) {
    context.log.error(`Could not perform drag and drop`);
    commands.error(e);
  }
};

/**
 * Gets the value of a given query parameter for the browser's current URL <br/>
 *   IE11 not currently supported
 * @param context - Sitespeed context variable
 * @param commands - Sitespeed commands variable
 * @param {string} queryParam - query parameter to get the value
 * @param {string} [queryString] - url containing query parameters
 * @returns {string} value of given query parameter
 */
module.exports.getQueryParameterValue = async (context, commands, queryParam, queryString) => {
  const driver = context.selenium.driver;
  if (!queryParam) {
    context.log.error('No query parameter passed');
  } else {
    let searchString = queryString;
    if (!queryString) {
      searchString = await driver.executeScript(function () {
        return window.location.search;
      });
    }

    const urlParams = new URLSearchParams(searchString);
    const queryValue = urlParams.get(queryParam);
    if (!queryValue) {
      await context.log.error(`${searchString} does not contain: ${queryParam}`);
    }
    return queryValue;
  }
};

/**
 * Refreshes the current page
 * @param {Object} context - Sitespeed context variable
 * @param {Object} commands - Sitespeed commands variable
 */
module.exports.refresh = async (context, commands) => {
  await context.log.info(`Refreshing page`);
  try {
    await commands.js.run('window.location.reload();');
  } catch (e) {
    await commands.error(e);
  }
};

/**
 * Gets the current url from the browser.
 * @param {Object} context - Sitespeed context variable
 * @param {Object} commands - Sitespeed commands variable
 * @returns {String} current url
 */
module.exports.getCurrentUrl = async (context, commands) => {
  const currentUrl = await commands.js.run(`return window.location.href;`);
  await context.log.info(`Current URL: ${currentUrl}`);
  return currentUrl;
};

/**
 * Verifies an element exists and calculates the wait time before it is removed from the page.
 * Useful for timing spinners where the revealed element is difficult to locate
 * @param {Object} context - Sitespeed context variable
 * @param {Object} commands - Sitespeed commands variable
 * @param {String} xpath - xpath of element
 * @param {number} timeout - maximum amount ms to wait to find an element
 * @returns {Number} length of time in ms before element was no longer found
 */
module.exports.waitForElementNonExistence = async (context, commands, xpath, timeout) => {
  const webdriver = context.selenium.webdriver;
  let until = webdriver.until;
  let Condition = webdriver.Condition;
  const driver = context.selenium.driver;

  const start = Date.now();

  try {
    await commands.wait.byXpath(xpath);
  } catch (e) {
    context.log.warn('Element not found.');
    return 0;
  }

  await context.log.info(`Waiting for : ${xpath} to not be displayed`);
  // eslint-disable-next-line no-shadow
  until.elementIsNotLocated = function elementsNotLocated(xpath) {
    // eslint-disable-next-line no-shadow
    return new Condition('for no element to be located by ' + xpath, function (driver) {
      return driver.findElements(xpath).then(function (elements) {
        return elements.length === 0;
      });
    });
  };

  await driver.wait(until.elementIsNotLocated(webdriver.By.xpath(xpath)), timeout || global.maxWaitTime || maxWaitTime);
  const end = Date.now() - start;
  await context.log.info(`${xpath} is no longer displayed after ${end} ms`);

  return end;
};

/**
 * Switches tab based on the index
 * @param {Object} context - Sitespeed context variable
 * @param {Number} tabIndex - index of the tab to switch to
 */
module.exports.switchTab = async (context, tabIndex) => {
  const driver = context.selenium.driver;
  const tabs = await driver.getAllWindowHandles();
  await context.log.info(`Switching tab`);
  await driver.switchTo().window(tabs[tabIndex]);
  if (tabIndex < tabs.length) {
    await driver.switchTo().window(tabs[tabIndex]);
  } else {
    await context.log.info(`the tab index does not exist`);
  }
};

/**
 * Opens a new tab in the current session
 * @param {Object} context - Sitespeed context variable
 * @param {String} url - url of new opened tab
 */
module.exports.openNewTab = async (context, url) => {
  const driver = context.selenium.driver;
  await driver.executeScript("window.open('" + url + "', '_blank');");
};

/**
 * Generates an integer of the given length
 * @param {Number} length - the length of the number
 * @returns {Number} a random number of a certain length
 */
module.exports.generateRandomInteger = length => {
  let minDigit = 1;
  let maxDigit = 9;
  let numZeroes = '';
  for (let i = 1; i < length; i++) {
    numZeroes += '0';
  }
  return Math.floor(
      parseInt(minDigit + numZeroes, 10) + Math.random() * Math.floor(parseInt(maxDigit + numZeroes, 10))
  );
};

/**
 * Generates an array of indexes in numerical order [1,2,3,4,etc]
 * @param {Number} count - number of indexes to generate
 * @returns [Number] array of indexes
 */
module.exports.generateArrayOfIndexes = (count) => {
  let indexArray = [];
  for (let i = 1; i <= count; i++) {
    indexArray.push(i);
  }
  return indexArray;
};

/**
 * Generates a string of random characters with given length
 * @param {Number} length - number of letters to generate
 * @returns {String} string of random characters
 */
module.exports.generateRandomString = (length) => {
  let result = '';
  let characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
  let charactersLength = characters.length;
  for (let i = 0; i < length; i++) {
    result += characters.charAt(Math.floor(Math.random() * charactersLength));
  }
  return result;
};

/**
 * Sends api call
 * @deprecated - use nucleus-networking-node package instead
 * @param {String} url - url of API endpoint
 * @param {Object} opts - options for request (request type, headers, etc)
 * @param {Object} postData - body for post requests
 * @returns {Promise} Promise that when resolved will be the return value of the api call
 */
module.exports.request = async (url, opts, postData) => {
  const lib = url.startsWith('https://') ? https : http;

  return new Promise((resolve, reject) => {
    const req = lib.request(url, opts, (res) => {
      if (res.statusCode < 200 || res.statusCode >= 304) {
        return reject(new Error(`Status Code: ${res.statusCode}`));
      }
      const data = [];
      res.on('data', (chunk) => {
        data.push(chunk);
      });
      res.on('end', () => {
        let body = '';
        try {
          body = JSON.parse(Buffer.concat(data).toString());
        } catch (error) {
          console.log('error parsing body:');
          console.log(body);
        }
        resolve({ body, headers: res.headers });
      });
    });
    req.on('error', reject);
    if (postData) {
      req.write(postData);
    }
    req.end();
  });
};

/**
 * Gets hogan values for the given template path and region
 * @private
 * @returns [String] - resolved hogan key/value pairs
 */
function _getHoganConfigForRegion(templatePath, region) {
  console.log(`Fetching configs from hogan...`);
  const fileContent = readFileSync(`${templatePath}/config.template.yaml`, `utf8`);

  const hogan = new Hogan({branch: 'master'});
  const hoganResponse = hogan.transformSync(`${region}`, fileContent);

  return hoganResponse.replace(/\\"/g, '')
    .replace(/"/g, '')
    .split(/\\n/);
}

/**
 * Determines whether or not given value is true
 * Handles cases where value is undefined or a string
 * @private
 * @returns Boolean - true if given value is true
 */
function _isTrue(value) {
  return value === true || value === 'true';
}

/**
 * Determines if current script is running as part of a load test
 * @returns Boolean - true if current script is part of a load test
 */
module.exports.isLoadTest = () => {
  return _isTrue(process.env.IS_LOAD_TEST) || _isTrue(global.isLoadTest);
};

/**
 * Gets the region based on environment variable or cli options
 * @returns String - region
 */
module.exports.getRegion = () => {
  let region = process.env.REGION;

  // expects cli option like --browsertime.configs.environment=T2
  process.argv.reverse().forEach(val => {
    if (val.includes('environment')) {
      region = val.split('=')[1];
    }
  });

  return region;
};

function _isScriptPath(str) {
  return str.endsWith('.js') && str.indexOf('plugins') === -1;
}

function _getAbsoluteConfigPath(str) {
  let configPath = str;
  let lastSlash = Number.NEGATIVE_INFINITY;

  do {
    lastSlash = configPath.lastIndexOf('/');
    configPath = configPath.slice(0, lastSlash);

    let basePath = path.resolve(configPath, 'configs');
    if(fs.existsSync(basePath)) {
      return basePath;
    }
    console.log(`not found under: ${configPath}`)
  } while(lastSlash > 0)

  throw new Error(`Config path not found for: ${str}`);
}

/**
 * Exposed for testing
 * Gets the path to the configs directory
 * @private
 * @returns String - path to the configs directory
 */
function _getBaseTemplatePath(str) {
  if(path.isAbsolute(str)){
    return _getAbsoluteConfigPath(str);
  }
  return str.split('/')[0] + '/configs';
}
module.exports._getBaseTemplatePath = _getBaseTemplatePath;

/**
 * Gets the template path based on the current script location
 * @private
 * @returns String - path to hogan template
 */
function _getTemplatePath() {
  let hasSetTemplatePath = false;
  let templatePath = '';
  process.argv.reverse().forEach(val => {
    if (!hasSetTemplatePath && _isScriptPath(val)) {
      templatePath = _getBaseTemplatePath(val);
      hasSetTemplatePath = true;
    }
  });
  return templatePath;
}

/**
 * Returns the hogan config for the region provided via argv.
 * Expected folder structure to place config.template.yaml should be {product_name}/configs/config.template.yaml
 * environment to be passed using ADDITIONAL CLI OPTIONS available in sitespeed, ex => --browsertime.configs.environment=T2
 * @returns {Object} - Object containing hogan configs for the region
 */
module.exports.getHoganSpecificConfigs = () => {
  let templatePath =  _getTemplatePath();
  let region = this.getRegion();
  const configPath = `${templatePath}/config.${region}.yaml`;

  if (existsSync(configPath)) {
    console.log(`Loading config from ${configPath}`);
    return yaml.load(readFileSync(configPath, { encoding: 'utf-8' }));
  }

  if (this.isLoadTest()) {
    throw new Error(`Can not run load test. No hogan template exists for ${configPath}`);
  }

  const resolvedHoganValues = _getHoganConfigForRegion(templatePath, region);
  resolvedHoganValues.forEach(function(element) {
    appendFileSync(configPath, element + '\r\n');
  });

  return yaml.load(readFileSync(configPath, { encoding: 'utf-8' }));
};