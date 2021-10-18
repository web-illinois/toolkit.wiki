Here is a full HTML Test page, connected to the dev site. You should be able to take this, paste it into a text file, and run it on your local machine. 

This does have the SkipTo link, but does not have the OneTrust cookie banner.

If you want to use the production version of the toolkit, make sure you change the toolkit URLs. 

To find sections you should particularly update for your site, look for ((things written in double parentheses like this)).

```html
<html>
<head>
<title>((Your page title goes here))</title>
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
<il-header>
    <div slot="wordmark">
        <il-unit-wordmark>
           <p class="parent">((The parent Unit or College your unit belongs to goes here))</p>
            <h1>((Your Site Name Goes Here))</h1>
        </il-unit-wordmark>
    </div>

    <il-search slot="search"></il-search>

    <nav slot="links" class="il-links" aria-label="Top">
        <ul>
            <li><a id="link-1" href="#">((Link 1))</a></li>
            <li><a href="#">((Link 2))</a></li>
            <li><a href="#">((Link 3))</a></li>
        </ul>
    </nav>

    <il-nav slot="navigation">
        <il-nav-section>
            <a href="https://www.google.com" slot="label">((Menu 1))</a>
            <ul class="il-subnav">
                <li>
                    <a href="https://www.google.com">((Menu 1 Item 1))</a>
                </li>
                <li>
                    <a href="#">((Menu 1 Item 2))</a>
                </li>
                <li>
                    <a href="#">((Menu 1 Item 3))</a>
                </li>
            </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">((Menu 2))</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">((Menu 2 Item 1))</a>
                    </li>
                    <li>
                        <a href="#">((Menu 2 Item 2))</a>
                    </li>
                    <li>
                        <a href="#">((Menu 2 Item 3))</a>
                    </li>
                </ul>
        </il-nav-section>
    </il-nav>
</il-header>
</header>
<main>
    <div class="il-formatted">
((... add your page content here ...))
    </div>
</main>
<footer>
 <il-footer>

  <div slot="contact" class="il-footer-contact uofi_address">
    <p><a href="/" id="link-1">((Your Department Goes Here))</a></p>
    <p>((Your Mailing Address Goes Here))</p>
    <p>((Urbana, IL 61801))</p>
    <p>((217-333-yourphone))</p>
    <p>Email: <a href="mailto:someone@illinois.edu">((youremailgoeshere@illinois.edu))</a></p>
  </div>

  <div slot="social" class="il-footer-social">
    <ul>
      <li>((Update these with your own social links))</li>
      <li><a href="https://www.instagram.com/educationillinois/"></a></li>
      <li><a href="https://www.facebook.com/educationatillinois?ref=ts"></a></li>
      <li><a href="https://twitter.com/edILLINOIS"></a></li>
      <li><a href="https://www.youtube.com/user/educationatillinois"></a></li>
      <li><a href="https://www.linkedin.com/in/educationatillinois"></a></li>
    </ul>
  </div>

  <div slot="parent" class="il-footer-parent">
    <p><a href="#">((Here's Another Organization))</a></p>
    <p><a href="#">((And Another Organization))</a></p>
  </div>

  <div class="il-footer-navigation">
    <div class="il-footer-navigation-column">
      <nav aria-label="Campus Footer Links">
        <h2>((Department Resources:))</h2>
        <ul>
          <li><a href="#">((Your Faculty & Staff))</a></li>
          <li><a href="#">((Your Undergraduate Studies))</a></li>
          <li><a href="#">((Your Graduate Students))</a></li>
        </ul>
      </nav>
      <nav aria-label="Campus Footer Links 2">
        <h2>((College Resources))</h2>
        <ul>
          <li><a href="#">((Your Contact Info))</a></li>
          <li><a href="#">((Your About Page))</a></li>
          <li><a href="#">((Your Donation Page))</a></li>
        </ul>
      </nav>
    </div>
    <div class="il-footer-navigation-column">
      <nav aria-label="Campus Footer Links 3">
        <h2>More Resources:</h2>
        <ul>
          <li><a href="#">((One))</a></li>
          <li><a href="#">((Two is a Really Really Long Item That Wraps Around))</a></li>
        </ul>
      </nav>
      <nav aria-label="Campus Footer Links 4">
        <h2>((University of Illinois Resources))</h2>
        <ul>
          <li><a href="#">((Some Resource))</a></li>
          <li><a href="#">((Some Other Resource))</a></li>
          <li><a href="#">((Yet Another Resource))</a></li>
        </ul>
      </nav>
    </div>
  </div>

  <nav slot="links" class="il-footer-links">
    <h2 class="il-invisible">Additional links</h2>
    <ul>
      <li><button id="ot-sdk-btn" class="ot-sdk-show-settings">About Cookies</button></li>
      <li><a href="https://www.vpaa.uillinois.edu/resources/web_privacy">Privacy Policy</a></li>
      <li><a href="https://illinois.edu/resources/website/copyright.html">&#169; 2021 University of Illinois Board of Trustees</a></li>
      <li><a href="#">((College Bylaws))</a></li>
      <li><a href="#">((Login))</a></li>
    </ul>
  </nav>

</il-footer>
</footer>
</html>
```