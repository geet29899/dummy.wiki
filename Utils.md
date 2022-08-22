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