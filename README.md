# ALT Travel

[**Explore the live site**](https://mari-09-m.github.io/ALTTravelALT/) · [Family tours](https://mari-09-m.github.io/ALTTravelALT/MariFamily.html) · [Contact form](https://mari-09-m.github.io/ALTTravelALT/MariContact.html) · [Mari’s portfolio](https://mari-09-m.github.io/Portfolia-Mari/)

ALT Travel is a group web development project built with HTML, CSS and JavaScript. Visitors can compare travel ideas for a solo trip, an anniversary or a family holiday. The family tour page introduces Mongolia through video, destination photography and interactive slides.

> **Demo only.** The contact and checkout forms simulate a submission in the browser. No booking or payment is processed. Use fictional details only.

## Try the site

| Start here | What to try | Source |
| --- | --- | --- |
| [Family tours](https://mari-09-m.github.io/ALTTravelALT/MariFamily.html) | Move between slides and expand a tour description. | [Slideshow](MariSlideJS.js) · [Read more](ReadMoreJS.js) |
| [Solo tours](https://mari-09-m.github.io/ALTTravelALT/solo.html) and [anniversary tours](https://mari-09-m.github.io/ALTTravelALT/anniversaryTour.html) | Compare how each page presents the trip for a different traveller. | [Solo](solo.html) · [Anniversary](anniversaryTour.html) |
| [Contact](https://mari-09-m.github.io/ALTTravelALT/MariContact.html) | Leave a required field blank and check the feedback. | [Contact logic](ContactJS.js) |

## How the front end works

The [family tour page](MariFamily.html) pairs [CSS styling](MariStyle.css) with JavaScript event handlers. The slider responds to the previous and next buttons and listens for the end of the animation before finishing the transition.

The [checkout script](PaymentJS.js) checks required fields, email format and input lengths before redirecting to a confirmation screen. These checks help visitors correct input mistakes. They cannot verify a card or authorise a payment. A production version would need a payment provider and server-side verification.

## Run locally

From the repository root, start a local server with Python 3.

~~~sh
python -m http.server 8000 --bind 127.0.0.1
~~~

Open [localhost:8000](http://127.0.0.1:8000/) in a browser. Keep the media folders in place so the relative links work. No build step is required.
