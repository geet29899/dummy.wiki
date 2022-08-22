const {
  getAttribute,
  resizeBrowser,
  keyboardStrike,
  getQueryParameterValue
} = require('@cvent-sitespeed/sitespeed-utils');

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