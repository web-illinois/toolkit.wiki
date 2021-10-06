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
<il-header>
    <div slot="wordmark">
        <il-unit-wordmark>
            <h1>College of Agricultural, Consumer & Environmental Sciences</h1>
        </il-unit-wordmark>
    </div>

    <il-search slot="search"></il-search>

    <nav slot="links" class="il-links" aria-label="Top">
        <ul>
            <li><a id="link-1" href="#">Apply</a></li>
            <li><a href="#">Donate</a></li>
            <li><a href="#">Contact</a></li>
        </ul>
    </nav>

    <il-nav slot="navigation">
        <il-nav-section>
            <a href="https://www.google.com" slot="label">About</a>
            <ul class="il-subnav">
                <li>
                    <a href="https://www.google.com">Overview of ACES</a>
                </li>
                <li>
                    <a href="#">Programs of Study</a>
                </li>
                <li>
                    <a href="#">Diversity</a>
                </li>
                <li>
                    <a href="#">Contact Us</a>
                </li>
                <li>
                    <a href="#">Visit</a>
                </li>
            </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">Academics</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">Programs of Study</a>
                    </li>
                    <li>
                        <a href="#">Future Students</a>
                    </li>
                    <li>
                        <a href="#">Admissions</a>
                    </li>
                    <li>
                        <a href="#">Student Life</a>
                    </li>
                    <li>
                        <a href="#">Current Students</a>
                    </li>
                    <li>
                        <a href="#">Study Abroad</a>
                    </li>
                    <li>
                        <a href="#">Career Services</a>
                    </li>
                    <li>
                        <a href="#">Student Diversity and Inclusion</a>
                    </li>
                    <li>
                        <a href="#">Contact Us</a>
                    </li>
                    <li>
                        <a href="#">Staff</a>
                    </li>
                </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">Research</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">Research Areas</a>
                    </li>
                    <li>
                        <a href="#">Research History</a>
                    </li>
                    <li>
                        <a href="#">Facilities</a>
                    </li>
                    <li>
                        <a href="#">Resources</a>
                    </li>
                    <li>
                        <a href="#">Safety and Compliance</a>
                    </li>
                    <li>
                        <a href="#">Civil Rights</a>
                    </li>
                    <li>
                        <a href="#">Staff</a>
                    </li>
                </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">Extension</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">About</a>
                    </li>
                    <li>
                        <a href="#">Staff</a>
                    </li>
                    <li>
                        <a href="#">Programs</a>
                    </li>
                </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">International</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">About</a>
                    </li>
                    <li>
                        <a href="#">International Engagements</a>
                    </li>
                    <li>
                        <a href="#">Resources</a>
                    </li>
                    <li>
                        <a href="#">Newsletter &amp; Publications</a>
                    </li>
                    <li>
                        <a href="#">Study Abroad</a>
                    </li>
                    <li>
                        <a href="#">Contact Us</a>
                    </li>
                    <li>
                        <a href="#">Events</a>
                    </li>
                    <li>
                        <a href="#">Staff</a>
                    </li>
                </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">News</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">Events</a>
                    </li>
                    <li>
                        <a href="#">#askACES Podcast</a>
                    </li>
                    <li>
                        <a href="#">Voices of ACES Blog</a>
                    </li>
                    <li>
                        <a href="#">Subscribe</a>
                    </li>
                    <li>
                        <a href="#">ACES Seminars</a>
                    </li>
                    <li>
                        <a href="#">COVID-19</a>
                    </li>
                </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">People</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">College Leadership</a>
                    </li>
                    <li>
                        <a href="#">Academic Department Heads</a>
                    </li>
                    <li>
                        <a href="#">Academic Units</a>
                    </li>
                    <li>
                        <a href="#">Administrative Units</a>
                    </li>
                </ul>
        </il-nav-section>
        <il-nav-section>
                <a href="#" slot="label">Giving</a>
                <ul class="il-subnav">
                    <li>
                        <a href="#">With ACES Priorities</a>
                    </li>
                    <li>
                        <a href="#">Ways to Give</a>
                    </li>
                    <li>
                        <a href="#">Give Now</a>
                    </li>
                    <li>
                        <a href="#">Alumni Association</a>
                    </li>
                    <li>
                        <a href="#">Student Committee</a>
                    </li>
                    <li>
                        <a href="#">4-H Foundation</a>
                    </li>
                </ul>
        </il-nav-section>
    </il-nav>
</il-header>
</header>
<main>
    <div class="il-formatted">
... add content here ...
    </div>
</main>
<footer>
 <il-footer>

  <div slot="contact" class="il-footer-contact uofi_address">
    <p><a href="/" id="link-1">Animal Science</a></p>
    <p>174 Bevier Hall, MC-000</p>
    <p>905 S. Goodwin Ave</p>
    <p>Urbana, IL 61801</p>
    <p>217-333-3165</p>
    <p>Email: <a href="mailto:ACES-ALEC@illinois.edu">ACES-ALEC@illinois.edu</a></p>
  </div>

  <div slot="social" class="il-footer-social">
    <ul>
      <li><a href="https://www.instagram.com/educationillinois/"></a></li>
      <li><a href="https://www.facebook.com/educationatillinois?ref=ts"></a></li>
      <li><a href="https://twitter.com/edILLINOIS"></a></li>
      <li><a href="https://www.youtube.com/user/educationatillinois"></a></li>
      <li><a href="https://www.linkedin.com/in/educationatillinois"></a></li>
    </ul>
  </div>

  <div slot="parent" class="il-footer-parent">
    <p><a href="#">College of Agricultural, Consumer and Environmental Sciences</a></p>
    <p><a href="#">Grainger College of Engineering</a></p>
    <p><a href="#">College of Education</a></p>
  </div>

  <div class="il-footer-navigation">
    <div class="il-footer-navigation-column">
      <nav aria-label="Campus Footer Links">
        <h2>Department Resources:</h2>
        <ul>
          <li><a href="#">Faculty & Staff</a></li>
          <li><a href="#">Undergraduate Studies</a></li>
          <li><a href="#">Graduate Students</a></li>
          <li><a href="#">Give to Department</a></li>
        </ul>
      </nav>
      <nav aria-label="Campus Footer Links 2">
        <h2>College Resources</h2>
        <ul>
          <li><a href="#">Contact ACES</a></li>
          <li><a href="#">About the College</a></li>
          <li><a href="#">Future Students</a></li>
        </ul>
      </nav>
    </div>
    <div class="il-footer-navigation-column">
      <nav aria-label="Campus Footer Links 3">
        <h2>More Resources:</h2>
        <ul>
          <li><a href="#">One</a></li>
          <li><a href="#">Two is a Really Really Long Item That Wraps Around</a></li>
        </ul>
      </nav>
      <nav aria-label="Campus Footer Links 4">
        <h2>University of Illinois Long Title of Resources</h2>
        <ul>
          <li><a href="#">Admissions</a></li>
          <li><a href="#">Covid Resources</a></li>
          <li><a href="#">Graduate Students</a></li>
          <li><a href="#">Give to Department</a></li>
        </ul>
      </nav>
    </div>
  </div>

  <nav slot="links" class="il-footer-links">
    <h2 class="il-invisible">Additional links</h2>
    <ul>
      <li><button id="ot-sdk-btn" class="ot-sdk-show-settings">About Cookies</button></li>
      <li><a href="#">Privacy Policy</a></li>
      <li>&#169; 2021 University of Illinois Board of Trustees</li>
      <li><a href="#">College Bylaws</a></li>
      <li><a href="#">Login</a></li>
    </ul>
  </nav>

</il-footer>
</footer>
</html>
```