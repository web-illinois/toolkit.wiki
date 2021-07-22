Here is a full HTML Test page, connected to the dev site. You should be able to take this, paste it into a text file, and run it on your local machine. 

This does have the SkipTo link, but does not have the OneTrust cookie banner.

If you want to use the production version of the toolkit, make sure you change the toolkit URLs. 

```html
<html>
<head>
<title>Testing Page</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<!-- Preconnect -->
<link rel="dns-prefetch" href="//cdn.brand.illinois.edu">
<link rel="dns-prefetch" href="//cdn.disability.illinois.edu">

<!-- Illinois Toolkit -->
<link rel="icon" href="https://cdn.brand.illinois.edu/favicon.ico">
<link rel="stylesheet" href="https://cdn.brand.illinois.edu/toolkit/dev/toolkit.css" media="all">
<script src="https://cdn.brand.illinois.edu/toolkit/dev/toolkit.js"></script>

<!-- SkipTo link -->
<script src="https://cdn.disability.illinois.edu/skipto.min.js"></script>
<script>var SkipToConfig = { 'settings': { 'skipTo': { displayOption: 'popup', colorTheme: 'illinois' } } };</script>

</head>
<body>
<header>
    <!-- Insert Header information here -->
</header>
<main>
    <!-- Insert Body information here here -->

<div class="il-formatted">
    <!-- Insert Formatted Body information here here -->

</div>
</main>
<footer>
        <!-- Insert Footer information here here -->
</footer>
</html>
```