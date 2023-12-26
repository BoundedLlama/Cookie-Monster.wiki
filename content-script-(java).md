chrome.runtime.onMessage.addListener(function (request, sender, sendResponse) {
  if (request.action === 'clearCookies') {
    chrome.cookies.getAll({ url: 'https://example.com' }, function (cookies) {
      for (var i = 0; i < cookies.length; i++) {
        chrome.cookies.remove({ url: 'https://example.com' + cookies[i].path, name: cookies[i].name });
      }
    });
  }
});
