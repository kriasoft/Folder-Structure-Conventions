Folder Structure Conventionsimport React, { useState } from "react";

export default function M2QuantumSite() { const [contact, setContact] = useState({ name: "", email: "", phone: "", message: "" }); const [submitted, setSubmitted] = useState(false);

const services = [ { id: 1, title: "DJ Music & Live Mixing", subtitle: "Clubs, Festivals, Private Events", desc: "High-energy DJ sets, custom remixes, and live stage performance with pro-grade sound setups.", icon: "🎧" }, { id: 2, title: "Wedding Tent & Event Production", subtitle: "Full wedding & event logistics", desc: "From tents and lighting to seating and event flow — turnkey event production for any scale.", icon: "⛺" }, { id: 3, title: "Photography", subtitle: "Candid, Portraits, Album-ready", desc: "Professional wedding and event photography with fast delivery and album design options.", icon: "📸" }, { id: 4, title: "Video Shoot & Editing", subtitle: "Music videos, Wedding films, Promos", desc: "Cinematic shoots, drone coverage, and color-graded edits ready for social and broadcast.", icon: "🎬" }, ];

const portfolio = [ { id: 1, title: "Summer EDM Set", type: "YouTube", src: "https://www.youtube.com/embed/dQw4w9WgXcQ" }, { id: 2, title: "Wedding Highlights", type: "Video", src: "https://www.youtube.com/embed/dQw4w9WgXcQ" }, { id: 3, title: "Photography: Gala", type: "Image", src: "https://images.unsplash.com/photo-1506806732259-c646c5fdd8d6?auto=format&fit=crop&w=1200&q=80" }, ];

function handleChange(e) { setContact({ ...contact, [e.target.name]: e.target.value }); }

async function handleSubmit(e) { e.preventDefault(); const endpoint = "https://formspree.io/f/yourFormId"; try { await fetch(endpoint, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(contact), }); setSubmitted(true); setContact({ name: "", email: "", phone: "", message: "" }); } catch (err) { console.error("Contact submit error", err); alert("Unable to send message. Replace the form endpoint with your real one."); } }

return ( <div className="min-h-screen bg-gray-50 text-gray-900 font-sans"> <header className="bg-white shadow"> <div className="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between"> <div className="flex items-center gap-4"> <div className="flex items-center justify-center h-12 w-12 rounded-full bg-gradient-to-br from-purple-600 to-indigo-500 text-white font-bold">M2</div> <div> <h1 className="text-2xl font-extrabold">M2 Quantum</h1> <p className="text-sm text-gray-500">Global DJ • Events • Photography • Video</p> </div> </div> <nav className="hidden md:flex gap-6 items-center text-sm"> <a href="#services" className="hover:text-indigo-600">Services</a> <a href="#portfolio" className="hover:text-indigo-600">Portfolio</a> <a href="#about" className="hover:text-indigo-600">About</a> <a href="#contact" className="font-semibold bg-indigo-600 text-white px-4 py-2 rounded-lg">Book Now</a> </nav> <div className="md:hidden"> <button aria-label="menu" className="p-2">☰</button> </div> </div> </header>

<section className="relative overflow-hidden">
    <div className="max-w-6xl mx-auto px-6 py-20 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
      <div>
        <h2 className="text-4xl md:text-5xl font-extrabold leading-tight">
          M2 Quantum — Sound, Vision & Events at a Global Level
        </h2>
        <p className="mt-4 text-gray-600">
          Premium DJ sets, wedding tents & event production, photography and cinematic video services — tailored for clubs, weddings, and corporate events worldwide.
        </p>
        <div className="mt-8 flex gap-4">
          <a href="#contact" className="inline-block bg-indigo-600 text-white px-6 py-3 rounded-lg font-semibold">Book a Consultation</a>
          <a href="#portfolio" className="inline-block border border-indigo-600 px-6 py-3 rounded-lg">Watch Portfolio</a>
        </div>
        <div className="mt-6 text-sm text-gray-500">Available for travel | Multi-lingual crews | Full production</div>
      </div>
      <div className="rounded-2xl overflow-hidden shadow-lg">
        <iframe title="M2 Quantum Showreel" className="w-full h-64 md:h-80" src="https://www.youtube.com/embed/dQw4w9WgXcQ" allowFullScreen />
      </div>
    </div>
  </section>

  <section id="services" className="max-w-6xl mx-auto px-6 py-12">
    <h3 className="text-2xl font-bold">Our Services</h3>
    <p className="text-gray-600 mt-1">Comprehensive event services — one vendor, multiple disciplines.</p>
    <div className="mt-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
      {services.map((s) => (
        <div key={s.id} className="bg-white p-6 rounded-2xl shadow-sm hover:shadow-lg transition">
          <div className="text-3xl mb-3">{s.icon}</div>
          <h4 className="font-semibold">{s.title}</h4>
          <div className="text-sm text-indigo-600">{s.subtitle}</div>
          <p className="mt-3 text-gray-600 text-sm">{s.desc}</p>
        </div>
      ))}
    </div>
  </section>

  <section id="portfolio" className="bg-white py-12">
    <div className="max-w-6xl mx-auto px-6">
      <div className="flex items-center justify-between">
        <h3 className="text-2xl font-bold">Portfolio</h3>
        <p className="text-sm text-gray-500">Selected mixes, event films and photo galleries.</p>
      </div>
      <div className="mt-6 grid grid-cols-1 md:grid-cols-3 gap-6">
        {portfolio.map((p) => (
          <div key={p.id} className="rounded-xl overflow-hidden shadow">
            {p.type === "Image" ? (
              <img src={p.src} alt={p.title} className="w-full h-48 object-cover" />
            ) : (
              <iframe title={p.title} className="w-full h-48" src={p.src} allowFullScreen />
            )}
            <div className="p-4">
              <h4 className="font-semibold">{p.title}</h4>
              <div className="text-xs text-gray-500 mt-1">{p.type}</div>
            </div>
          </div>
        ))}
      </div>
    </div>
  </section>

  <section id="about" className="max-w-6xl mx-auto px-6 py-12">
    <div className="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
      <div>
        <h3 className="text-2xl font-bold">About M2 Quantum</h3>
        <p className="mt-3 text-gray-600">M2 Quantum blends musical creativity with production excellence. We provide end-to-end services — sound, tents, lighting, photography and video — so clients get a single-team experience and consistent quality.</p>
        <ul className="mt-4 space-y-2 text-gray-700">
          <li>• Global bookings & artist management</li>
          <li>• In-house production and logistics</li>
          <li>• Multilingual teams for destination weddings</li>
          <li>• Fast turnaround on edits and albums</li>
        </ul>
      </div>
      <div className="rounded-xl overflow-hidden shadow-lg">
        <img src="https://images.unsplash.com/photo-1517167685286-5c6b5f9f1d9f?auto=format&fit=crop&w=1200&q=80" alt="About M2" className="w-full h-64 object-cover" />
      </div>
    </div>
  </section>

  <section id="contact" className="bg-gradient-to-b from-gray-50 to-white py-12">
    <div className="max-w-4xl mx-auto px-6">
      <div className="bg-white shadow-lg rounded-2xl p-8">
        <h3 className="text-xl font-bold">Book M2 Quantum</h3>
        <p className="text-gray-600 mt-1">Tell us about your event — we’ll reply with availability and a quote within 48 hours.</p>
        {submitted ? (
          <div className="mt-6 p-4 bg-green-50 rounded">Thanks — we received your request. We'll get back soon.</div>
        ) : (
          <form onSubmit={handleSubmit} className="mt-6 grid grid-cols-1 md:grid-cols-2 gap-4">
            <input name="name" value={contact.name} onChange={handleChange} required placeholder="Full name" className="p-3 border rounded" />
            <input name="email" value={contact.email} onChange={handleChange} required placeholder="Email" className="p-3 border rounded" />
            <input name="phone" value={contact.phone} onChange={handleChange} placeholder="Phone / WhatsApp" className="p-3 border rounded" />
            <input name="message" value={contact.message} onChange={handleChange} placeholder="Event details (date, city, guests)" className="p-3 border rounded col-span-1 md:col-span-2" />
            <button type="submit" className="col-span-1 md:col-span-2 bg-indigo-600 text-white px-6 py-3 rounded-lg font-semibold">Send Booking Request</button>
          </form>
        )}
        <div className="mt-6 text-sm text-gray-500">Or contact us on WhatsApp: <a href="https://wa.me/1234567890" className="text-indigo-600">+1 234 567 890</a></div>
      </div>
    </div>
  </section>

  <footer className="bg-white border-t mt-12">
    <div className="max-w-6xl mx-auto px-6 py-8 flex flex-col md:flex-row justify-between items-start md:items-center gap-6">
      <div>
        <div className="flex items-center gap-3 mb-2">
          <div className="h-10 w-10 rounded-full bg-gradient-to-br from-purple-600 to-indigo-500 text-white flex items-center justify-center">M2</div>
          <div>
            <div className="font-semibold">M2 Quantum</div>
            <div className="text-xs text-gray-500">Global DJ & Events</div>
          </div>
        </div>
        <div className="text-xs text-gray-500">© {new Date().getFullYear()} M2 Quantum. All rights reserved.</div>
        <div className="text-sm text-gray-600 mt-2">📍 हमारा पता: 123 एम.जी. रोड, मुंबई, महाराष्ट्र, भारत 400001</div>
      </div>
      <div className="flex gap-6">
        <div>
          <div className="font-semibold">Services</div>
          <div className="text-sm text-gray-600">DJ • Weddings • Photography • Video</div>
        </div>
        <div>
          <div className="font-semibold">Connect</div>
          <div className="text-sm text-gray-600">Instagram • YouTube • Facebook</div>
        </div>
      </div>
    </div>
  </footer>
</div>

); }


============================

> Folder structure options and naming conventions for software projects

### A typical top-level directory layout

    .
    ├── build                   # Compiled files (alternatively `dist`)
    ├── docs                    # Documentation files (alternatively `doc`)
    ├── src                     # Source files (alternatively `lib` or `app`)
    ├── test                    # Automated tests (alternatively `spec` or `tests`)
    ├── tools                   # Tools and utilities
    ├── LICENSE
    └── README.md

> Use short lowercase names at least for the top-level files and folders except
> `LICENSE`, `README.md`

### Source files

The actual source files of a software project are usually stored inside the
`src` folder. Alternatively, you can put them into the `lib` (if you're
developing a library), or into the `app` folder (if your application's source
files are not supposed to be compiled).

> **Samples**: [jQuery](https://github.com/jquery/jquery) `src`, [Node.js](https://github.com/nodejs/node) `lib` and `src`, [D3.js](https://github.com/mbostock/d3) `src`, [AngularJS](https://github.com/angular/angular.js) `src`, [Adobe Brackets](https://github.com/adobe/brackets) `src`, [three.js](https://github.com/mrdoob/three.js) `src`, [Express](https://github.com/visionmedia/express) `lib`, [Socket.IO](https://github.com/LearnBoost/socket.io) `lib`, [Less.js](https://github.com/less/less.js) `lib`, [Redis](https://github.com/antirez/redis) `src`, [Ace](https://github.com/ajaxorg/ace) `lib`, [Semantic UI](https://github.com/Semantic-Org/Semantic-UI) `src`, [Zepto.js](https://github.com/madrobby/zepto) `src`, [Emscripten](https://github.com/kripken/emscripten) `src`, [RethinkDB](https://github.com/rethinkdb/rethinkdb) `src`, [Bitcoin](https://github.com/bitcoin/bitcoin) `src`, [MongoDB](https://github.com/mongodb/mongo) `src`, [Facebook React](https://github.com/facebook/react) `src`, [Rust](https://github.com/mozilla/rust) `src`, [ASP.NET](https://aspnetwebstack.codeplex.com/SourceControl/latest) `src`, [SignalR](https://github.com/SignalR/SignalR) `src`, [libgit2](https://github.com/libgit2/libgit2) `src`

### Automated tests

Automated tests are usually placed into the `test` or, less commonly, into the `spec` or `tests` folder.

> **Q: Why tests are placed into a separate folder, as opposed to having them closer to the code under test?**
>
> **A:** Because you don't want to test the code, you want to test the *program*.

    .
    ├── ...
    ├── test                    # Test files (alternatively `spec` or `tests`)
    │   ├── benchmarks          # Load and stress tests
    │   ├── integration         # End-to-end, integration tests (alternatively `e2e`)
    │   └── unit                # Unit tests
    └── ...

> **Samples**: [jQuery](https://github.com/jquery/jquery), [Node.js](https://github.com/joyent/node), [D3.js](https://github.com/mbostock/d3), [AngularJS](https://github.com/angular/angular.js), [Adobe Brackets](https://github.com/adobe/brackets), [three.js](https://github.com/mrdoob/three.js), [Express](https://github.com/visionmedia/express), [Socket.IO](https://github.com/LearnBoost/socket.io), [Less.js](https://github.com/less/less.js), [Bower](https://github.com/bower/bower), [Mozilla PDF.js](https://github.com/mozilla/pdf.js), [Grunt](https://github.com/gruntjs/grunt), [Gulp](https://github.com/gulpjs/gulp), [Semantic UI](https://github.com/Semantic-Org/Semantic-UI), [Zepto.js](https://github.com/madrobby/zepto), [Jade](https://github.com/visionmedia/jade), [RethinkDB](https://github.com/rethinkdb/rethinkdb), [Vagrant](https://github.com/mitchellh/vagrant), [Sails.js](https://github.com/balderdashy/sails), [GitHub Hubot](https://github.com/github/hubot), [Facebook React](https://github.com/facebook/react), [Ansible](https://github.com/ansible/ansible), [ASP.NET](https://aspnetwebstack.codeplex.com/SourceControl/latest), [browserify](https://github.com/substack/node-browserify), [Paper.js](https://github.com/paperjs/paper.js), [Julia](https://github.com/JuliaLang/julia), [Karma](https://github.com/karma-runner/karma)

### Documentation files

Often it is beneficial to include some reference data into the project, such as
Rich Text Format (RTF) documentation, which is usually stored into the `docs`
or, less commonly, into the `doc` folder.

    .
    ├── ...
    ├── docs                    # Documentation files (alternatively `doc`)
    │   ├── TOC.md              # Table of contents
    │   ├── faq.md              # Frequently asked questions
    │   ├── misc.md             # Miscellaneous information
    │   ├── usage.md            # Getting started guide
    │   └── ...                 # etc.
    └── ...

> **Samples**: [HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate) `docs`, [Backbone](https://github.com/jashkenas/backbone) `docs`, [three.js](https://github.com/mrdoob/three.js) `docs`, [GitLab](https://github.com/gitlabhq/gitlabhq) `doc`, [Underscore.js](https://github.com/jashkenas/underscore) `docs`, [Grunt](https://github.com/gruntjs/grunt) `docs`, [Emscripten](https://github.com/kripken/emscripten) `docs`, [RequireJS](https://github.com/jrburke/requirejs) `docs`, [GitHub Hubot](https://github.com/github/hubot) `docs`, [Twitter Flight](https://github.com/flightjs/flight) `doc`, [Video.js](https://github.com/videojs/video.js) `docs`, [Bitcoin](https://github.com/bitcoin/bitcoin) `doc`, [MongoDB](https://github.com/mongodb/mongo) `docs`, [libgit2](https://github.com/libgit2/libgit2) `docs`, [Stylus](https://github.com/stylus/stylus) `docs`, [Gulp](https://github.com/gulpjs/gulp) `docs`, [Apache httpd](https://github.com/apache/httpd) `docs`, [Windows Terminal](https://github.com/microsoft/terminal/tree/main) `doc`, [OpenTelemetry .NET](https://github.com/open-telemetry/opentelemetry-dotnet) `docs`

### Scripts

...

### Tools and utilities

...

### Compiled files

...

### 3rd party libraries

...

### License information

If you want to share your work with others, please consider choosing an open
source license and include the text of the license into your project.
The text of a license is usually stored in the `LICENSE` (or `LICENSE.txt`,
`LICENSE.md`) file in the root of the project.

> You’re under no obligation to choose a license and it’s your right not to
> include one with your code or project. But please note that opting out of
> open source licenses doesn’t mean you’re opting out of copyright law.
> 
> You’ll have to check with your own legal counsel regarding your particular
> project, but generally speaking, the absence of a license means that default
> copyright laws apply. This means that you retain all rights to your source
> code and that nobody else may reproduce, distribute, or create derivative
> works from your work. This might not be what you intend.
>
> Even in the absence of a license file, you may grant some rights in cases
> where you publish your source code to a site that requires accepting terms
> of service. For example, if you publish your source code in a public
> repository on GitHub, you have accepted the [Terms of Service](https://help.github.com/articles/github-terms-of-service)
> which do allow other GitHub users some rights. Specifically, you allow others
> to view and fork your repository.

For more info on how to choose a license for an open source project, please
refer to http://choosealicense.com
