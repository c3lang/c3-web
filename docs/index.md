---
hide:
  - navigation
  - toc
  - edit
search:
  exclude: true
---

<style>
  /* Hide the site name and page title in the header, only on this page */
  .md-header__title .md-header__topic,
  .md-source-file,
  .md-footer-meta {
    display: none !important;
  }

  .md-header {
    position: absolute !important;
  }

  .md-container {
    margin-top: 0 !important;
  }

  /* Standard variable override for landing page transparency */
  [data-md-color-scheme="default"] .md-header {
    --md-header-bg-color: transparent;
    --md-header-fg-color: var(--md-default-fg-color);
    box-shadow: none;
  }

  /* Ensure icons and logo respect the transparent state */
  [data-md-color-scheme="default"] .md-header .md-header__button {
    color: inherit;
  }

  [data-md-color-scheme="default"] .md-header .md-search__form {
    background-color: #e5e7eb;
  }

  [data-md-color-scheme="default"] .md-header .md-search__form:hover {
    background-color: rgba(0, 0, 0, 0.12);
  }

  [data-md-color-scheme="default"] .md-header__button.md-logo img,
  [data-md-color-scheme="default"] .md-header__button.md-logo svg {
    filter: none !important;
  }

  /* Specific fixes for light mode visibility on landing page */
  [data-md-color-scheme="default"] .lp-title {
    color: #1f2937 !important;
  }

  /* Thick, blurred streak that fades to oblivion at the tips */
  hr {
    border: 0;
    height: 12px;
    margin: 5rem 0;
    background: color-mix(in srgb, var(--md-primary-fg-color), transparent 30%);
    mask-image: linear-gradient(to right, transparent, black 50%, transparent);
    -webkit-mask-image: linear-gradient(to right, transparent, black 50%, transparent);
    filter: blur(2px);
  }

</style>

<main style="padding-top: 2rem;">
  <div class="lp-max-w">
    <div class="lp-grid-2">
      <div style="display: flex; flex-direction: column; gap: 0.5rem; justify-content: center; align-items: center; text-align: center;">
        <!-- Logo shifted here -->
        <div style="display: flex; justify-content: center; margin-bottom: 1rem; position: relative;">
          <div class="lp-logo-aura"></div>
          <a href="getting-started/hello-world/" style="display: contents;">
            <img src="assets/logo.svg" alt="C3 Language logo" class="lp-hero-logo" width="353" height="217" fetchpriority="high" style="width: min(100%, 22rem); height: auto; aspect-ratio: 353 / 217;">
            <span class="lp-hero-tooltip">Getting Started <span>→</span></span>
          </a>
        </div>

        <h1 class="lp-title">The <span class="lp-gradient-text">C3</span> Programming Language</h1>
        <p class="lp-subtitle">The Ergonomic, Safe and Familiar Evolution of C</p>
        <div style="display: flex; flex-direction: column; gap: 0.25rem; margin-top: 0.5rem; align-items: center;">
          <div class="lp-download-group" style="justify-content: center;">
            <a id="main-download-btn" href="getting-started/prebuilt-binaries/" class="lp-get-started-btn">
              <span>Download C3 for <span id="os-name">Linux</span></span>
            </a>
            <a href="https://github.com/c3lang/c3c/releases/latest/download/c3-windows.zip" class="lp-icon-btn" title="Download for Windows">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="20" height="20"><path fill="currentColor" d="M2 3h9v9H2zm9 19H2v-9h9zM21 3v9h-9V3zm0 19h-9v-9h9z"/></svg>
            </a>
            <a href="https://github.com/c3lang/c3c/releases/latest/download/c3-macos.zip" class="lp-icon-btn" title="Download for macOS">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="20" height="20"><path fill="currentColor" d="M18.71 19.5c-.83 1.24-1.71 2.45-3.05 2.47-1.34.03-1.77-.79-3.29-.79-1.53 0-2 .77-3.27.82-1.31.05-2.3-1.32-3.14-2.53C4.25 17 2.94 12.45 4.7 9.39c.87-1.52 2.43-2.48 4.12-2.51 1.28-.02 2.5.87 3.29.87.78 0 2.26-1.07 3.81-.91.65.03 2.47.26 3.64 1.98-.09.06-2.17 1.28-2.15 3.81.03 3.02 2.65 4.03 2.68 4.04-.03.07-.42 1.44-1.38 2.83M13 3.5c.73-.83 1.94-1.46 2.94-1.5.13 1.17-.34 2.35-1.04 3.19-.69.85-1.83 1.51-2.95 1.42-.15-1.15.41-2.35 1.05-3.11"/></svg>
            </a>
            <a href="https://github.com/c3lang/c3c/releases/latest/download/c3-linux-static.tar.gz" class="lp-icon-btn" title="Download for Linux">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="20" height="20"><path fill="currentColor" d="M14.62 8.35c-.42.28-1.75 1.04-1.95 1.19-.39.31-.75.29-1.14-.01-.2-.16-1.53-.92-1.95-1.19-.48-.31-.45-.7.08-.92 1.64-.69 3.28-.64 4.91.03.49.21.51.6.05.9m7.22 7.28c-.93-2.09-2.2-3.99-3.84-5.66a4.3 4.3 0 0 1-1.06-1.88c-.1-.33-.17-.67-.24-1.01-.2-.88-.29-1.78-.7-2.61-.73-1.58-2-2.4-3.84-2.47-1.81.05-3.16.81-3.95 2.4-.21.43-.36.88-.46 1.34-.17.76-.32 1.55-.5 2.32-.15.65-.45 1.21-.96 1.71-1.61 1.57-2.9 3.37-3.88 5.35-.14.29-.28.58-.37.88-.19.66.29 1.12.99.96.44-.09.88-.18 1.3-.31.41-.15.57-.05.67.35.65 2.15 2.07 3.66 4.24 4.5 4.12 1.56 8.93-.66 9.97-4.58.07-.27.17-.37.47-.27.46.14.93.24 1.4.35.49.09.85-.16.92-.64.03-.26-.06-.49-.16-.73"/></svg>
            </a>
          </div>
          <div style="display: flex; align-items: center; gap: 0.5rem; font-size: 0.75rem; color: var(--md-default-fg-color--light); margin-left: 0.25rem;">
            <span style="font-weight: 700; color: var(--md-default-fg-color);">{{ latest_version }}</span>
            <span style="color: #d1d5db;">|</span>
            <a href="getting-started/prebuilt-binaries/" style="color: inherit; text-decoration: none; font-weight: 500;">
              View all platforms
            </a>
            <svg class="w-2.5 h-2.5" width="16" height="16" viewBox="0 0 16 16" fill="none"> <path d="M5.27921 2L10.9257 7.64645C11.1209 7.84171 11.1209 8.15829 10.9257 8.35355L5.27921 14" stroke="currentColor" stroke-width="2" stroke-linecap="round"></path> </svg>
            <a id="install-guide-link" href="getting-started/prebuilt-binaries/" style="color: inherit; text-decoration: none; font-weight: 500;">
              Installation Guide
            </a>
          </div>
          <div style="display: flex; gap: 0.5rem; justify-content: center; flex-wrap: wrap;">
            <a href="getting-started/introduction/" class="lp-get-started-btn lp-read-docs-btn">
              <span>Read the Docs</span>
            </a>
            <a href="https://play.c3-lang.org/" class="lp-get-started-btn lp-read-docs-btn" style="gap: 0.25rem;">
              <svg width="40" height="40" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M4.5 6L5.25 5.25H18.75L19.5 6V18L18.75 18.75H5.25L4.5 18V6ZM6 6.75V17.25H18V6.75H6ZM10.1894 12L7.71973 9.5303L8.78039 8.46964L12.3107 12L8.78039 15.5303L7.71973 14.4696L10.1894 12ZM12 15.75H15.75V14.25H12V15.75Z" fill="currentColor"/></svg>
              <span>Try it online</span>
            </a>
          </div>
        </div>
      </div>

      <div class="lp-code-wrapper">
        <div class="lp-code-header">
          <div class="lp-code-dots">
            <div class="lp-code-dot" style="background-color: #ef4444;"></div>
            <div class="lp-code-dot" style="background-color: #f59e0b;"></div>
            <div class="lp-code-dot" style="background-color: #10b981;"></div>
          </div>
          <div class="lp-code-select-wrapper">
            <select class="lp-code-select">
              <option value="tab-0">Hello World</option>
              <option value="tab-1">Optionals</option>
              <option value="tab-2">Reflection</option>
              <option value="tab-3">Generics</option>
              <option value="tab-4">Distinct types and aliases</option>
            </select>
          </div>
        </div>
        <div class="lp-code-content">
          <div id="tab-0" class="lp-tab-content active">

```c3
module hello;
import std::io;

fn void main()
{
    io::printn("Hello, World!");
}
```

          </div>
          <div id="tab-1" class="lp-tab-content">

```c3
import std::io;

excuse DIVISION_BY_ZERO;

fn int? divide_int(int x, int y)
{
	if (!y) return DIVISION_BY_ZERO~;
	return x / y;
}

fn void main()
{
	int a = 4;
	int b = 0;
	int? x = divide_int(a, b);
	// int y = x * 2 this would be an error here

	if (catch err = x)
	{
		// Running if b == 0
		io::printfn("Had error: '%s'.", err);
		return;
	}
	// x is a normal "int" now,
	// so this works:
	int y = x * 2;
}
```

          </div>
          <div id="tab-2" class="lp-tab-content">

```c3
macro print_fields($Type)
{
    $foreach $field : $Type::members:
        io::printfn("Field %s, offset: %s, size: %s",
                $field.name, $field.offset, $field.size);
    $endforeach
}

fn void main() { print_fields(Foo); }
```

          </div>
          <div id="tab-3" class="lp-tab-content">

```c3
struct Stack <Type>
{
    sz capacity;
    sz size;
    Type* elems;
}

fn void Stack.push(Stack* this, Type element)
{
    // ... implementation
    this.elems[this.size++] = element;
}
```

          </div>
          <div id="tab-4" class="lp-tab-content">

```c3
import std::io;

alias MyInt = int;
typedef MyId = int;

fn void main()
{
	MyInt x = 27;
	MyId y = (MyId)3;
	int a = x;
	// int b = y; <- This doesn't work

	// Explicit conversion works
	x += (int)y;

	io::printfn("%s %s", y, x);
}
```

          </div>
        </div>
      </div>

      <script>
        (function() {
          const wrapper = document.querySelector('.lp-code-wrapper');
          if (!wrapper) return;
          const select = wrapper.querySelector('.lp-code-select');

          function autoZoom() {
            const activeTab = wrapper.querySelector('.lp-tab-content.active');
            if (!activeTab) return;
            const code = activeTab.querySelector('code');
            const content = wrapper.querySelector('.lp-code-content');
            if (!code || !content) return;

            content.style.zoom = "1";
            requestAnimationFrame(() => {
              const containerWidth = wrapper.clientWidth - 20;
              const contentWidth = code.scrollWidth;
              if (contentWidth > containerWidth) {
                const factor = containerWidth / contentWidth;
                content.style.zoom = Math.max(0.6, factor);
              }
            });
          }

          function syncTab() {
            wrapper.querySelectorAll('.lp-tab-content').forEach(c => c.classList.remove('active'));
            const target = wrapper.querySelector(`#${select.value}`);
            if (target) {
              target.classList.add('active');
              autoZoom();
              setTimeout(autoZoom, 100);
            }
          }

          document.addEventListener('change', e => {
            if (e.target.closest('.lp-code-select')) syncTab();
          });

          window.addEventListener('resize', autoZoom);

          // Sync on initial load to match browser-persisted dropdown state
          if (select) syncTab();
        })();
      </script>
    </div>
  </div>
</main>

<hr style="height: 2px; margin: 2.5rem auto 0 auto; background-color: var(--md-default-fg-color--lightest); border: none;">

<div class="lp-max-w" style="margin-top: 1rem;">
  <div class="lp-features-top">
    <!-- Left Column: Top 3 Features -->
    <div class="lp-feature-list">
      <div class="lp-feature-item">
        <div class="lp-feature-icon-circle">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="48" height="48"><path fill="currentColor" d="m15.45 15.97.42 2.44c-.26.14-.68.27-1.24.39-.57.13-1.24.2-2.01.2-2.21-.04-3.87-.7-4.98-1.96-1.14-1.27-1.68-2.88-1.68-4.83C6 9.9 6.68 8.13 8 6.89 9.28 5.64 10.92 5 12.9 5c.75 0 1.4.07 1.94.19s.94.25 1.2.4l-.6 2.49-1.04-.34c-.4-.1-.87-.15-1.4-.15-1.15-.01-2.11.36-2.86 1.1-.76.73-1.14 1.85-1.18 3.34.01 1.36.37 2.42 1.08 3.2.71.77 1.7 1.17 2.99 1.18l1.33-.12c.43-.08.79-.19 1.09-.32"/></svg>
        </div>
        <div class="lp-feature-content">
          <h3><a href="language-common/cinterop/">Full C ABI Compatibility</a></h3>
          <p>C3 fits right into your C/C++ application with full C ABI compatibility out of the box: no need for special "C compatible" types or functions, no limitations on what C3 features you can use from C.</p>
        </div>
      </div>
      <div class="lp-feature-item">
        <div class="lp-feature-icon-circle">
        <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24"><path fill="currentColor" d="M21.993 7.95a.96.96 0 0 0-.029-.214c-.007-.025-.021-.049-.03-.074-.021-.057-.04-.113-.07-.165-.016-.027-.038-.049-.057-.075-.032-.045-.063-.091-.102-.13-.023-.022-.053-.04-.078-.061-.039-.032-.075-.067-.12-.094-.004-.003-.009-.003-.014-.006l-.008-.006-8.979-4.99a1.002 1.002 0 0 0-.97-.001l-9.021 4.99c-.003.003-.006.007-.011.01l-.01.004c-.035.02-.061.049-.094.073-.036.027-.074.051-.106.082-.03.031-.053.067-.079.102-.027.035-.057.066-.079.104-.026.043-.04.092-.059.139-.014.033-.032.064-.041.1a.975.975 0 0 0-.029.21c-.001.017-.007.032-.007.05V16c0 .363.197.698.515.874l8.978 4.987.001.001.002.001.02.011c.043.024.09.037.135.054.032.013.063.03.097.039a1.013 1.013 0 0 0 .506 0c.033-.009.064-.026.097-.039.045-.017.092-.029.135-.054l.02-.011.002-.001.001-.001 8.978-4.987c.316-.176.513-.511.513-.874V7.998c0-.017-.006-.031-.007-.048zm-10.021 3.922L5.058 8.005 7.82 6.477l6.834 3.905-2.682 1.49zm.048-7.719L18.941 8l-2.244 1.247-6.83-3.903 2.153-1.191zM13 19.301l.002-5.679L16 11.944V15l2-1v-3.175l2-1.119v5.705l-7 3.89z"></path></svg>
        </div>
        <div class="lp-feature-content">
          <h3><a href="language-fundamentals/modules/">Module System</a></h3>
          <p>A simple and straightforward module system that doesn't get in the way, with defaults that make sense.</p>
        </div>
      </div>
      <div class="lp-feature-item">
        <div class="lp-feature-icon-circle">
          <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24"><path fill="currentColor" d="M7 2H5v3H2v2h3v3h2V7h3V5H7V2zm7 3h8v2h-8zm0 10h8v2h-8zm0 4h8v2h-8zm-5.71-4.71L6 16.59l-2.29-2.3-1.42 1.42L4.59 18l-2.3 2.29 1.42 1.42L6 19.41l2.29 2.3 1.42-1.42L7.41 18l2.3-2.29-1.42-1.42z"/></svg>
        </div>
        <div class="lp-feature-content">
          <h3><a href="generic-programming/operator-overloading/">Operator Overloading</a></h3>
          <p>C3 empowers you with precise, purpose-built operator overloading — no C++ baggage, just clean, expressive code. Ideal for vectors, matrices, and fixed-point math that reads exactly how it should.</p>
        </div>
      </div>
    </div>

    <!-- Right Column: Evolution Statement -->
    <div class="lp-evolution-section">
      <h2 style="font-weight: 800; margin-top: 0;">C3 is an evolution, not a revolution: <span class="lp-gradient-text">The speed of C, shaped for modern software.</span></h2>
       <p>C3 is a general-purpose programming language with systems-level performance, that scales from drivers and embedded software to games, desktop applications, servers, and developer tools.</p>
      <p>It builds on the syntax and semantics of the C language, bringing modern ergonomics and ease of development while remaining simple and familiar to C/C++ programmers.</p>
      <p style="margin: 0;">Thanks to full ABI compatibility with C, it's possible to mix C and C3 in the same project with no effort. As a demonstration, <a href="https://github.com/c3lang/vkQuake" target="_blank" style="color: var(--md-primary-fg-color); font-weight: 600;">vkQuake</a> was compiled with a small portion of the code converted to C3 and compiled with the c3c compiler.</p>
    </div>
  </div>

<hr style="height: 2px; margin: 4rem auto 4rem auto; background-color: var(--md-default-fg-color--lightest); border: none;">

  <!-- Bottom Grid: 8 Features -->
  <div class="lp-feature-grid-8">
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
      <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24">
        <path d="M6 14c-2.206 0-4 1.794-4 4s1.794 4 4 4a4.003 4.003 0 0 0 3.998-3.98H10V16h4v2.039h.004A4.002 4.002 0 0 0 18 22c2.206 0 4-1.794 4-4s-1.794-4-4-4h-2v-4h2c2.206 0 4-1.794 4-4s-1.794-4-4-4-4 1.794-4 4v2h-4V5.98h-.002A4.003 4.003 0 0 0 6 2C3.794 2 2 3.794 2 6s1.794 4 4 4h2v4H6zm2 4c0 1.122-.879 2-2 2s-2-.878-2-2 .879-2 2-2h2v2zm10-2c1.121 0 2 .878 2 2s-.879 2-2 2-2-.878-2-2v-2h2zM16 6c0-1.122.879-2 2-2s2 .878 2 2-.879 2-2 2h-2V6zM6 8c-1.121 0-2-.878-2-2s.879-2 2-2 2 .878 2 2v2H6zm4 2h4v4h-4v-4z"/>
      </svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="generic-programming/macros/">Compile Time and Semantic Macros</a></h3>
        <p>Unlock the full power of compile-time code with macros that read like functions — clearer, stronger, and miles beyond C's preprocessor.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M10 11H7.101l.001-.009a4.956 4.956 0 0 1 .752-1.787 5.054 5.054 0 0 1 2.2-1.811c.302-.128.617-.226.938-.291a5.078 5.078 0 0 1 2.018 0 4.978 4.978 0 0 1 2.525 1.361l1.416-1.412a7.036 7.036 0 0 0-2.224-1.501 6.921 6.921 0 0 0-1.315-.408 7.079 7.079 0 0 0-2.819 0 6.94 6.94 0 0 0-1.316.409 7.04 7.04 0 0 0-3.08 2.534 6.978 6.978 0 0 0-1.054 2.505c-.028.135-.043.273-.063.41H2l4 4 4-4zm4 2h2.899l-.001.008a4.976 4.976 0 0 1-2.103 3.138 4.943 4.943 0 0 1-1.787.752 5.073 5.073 0 0 1-2.017 0 4.956 4.956 0 0 1-1.787-.752 5.072 5.072 0 0 1-.74-.61L7.05 16.95a7.032 7.032 0 0 0 2.225 1.5c.424.18.867.317 1.315.408a7.07 7.07 0 0 0 2.818 0 7.031 7.031 0 0 0 4.395-2.945 6.974 6.974 0 0 0 1.053-2.503c.027-.135.043-.273.063-.41H22l-4-4-4 4z"/></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="generic-programming/reflection/">Runtime and compile-time reflection</a></h3>
        <p>Type introspection available both at compile time and runtime, powering flexible macros and functions.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M11.587 6.999H7.702a2 2 0 0 0-1.88 1.316l-3.76 10.342c-.133.365-.042.774.232 1.049l.293.293 6.422-6.422c-.001-.026-.008-.052-.008-.078a1.5 1.5 0 1 1 1.5 1.5c-.026 0-.052-.007-.078-.008l-6.422 6.422.293.293a.997.997 0 0 0 1.049.232l10.342-3.761a2 2 0 0 0 1.316-1.88v-3.885L19 10.414 13.586 5l-1.999 1.999zm8.353 2.062-5-5 2.12-2.121 5 5z"/></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="language-common/contracts/">Gradual Contracts</a></h3>
        <p>C3 brings programming-by-contract to the mainstream with unobtrusive contracts that are used to express both runtime and compile-time constraints.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M8.293 6.293 2.586 12l5.707 5.707 1.414-1.414L5.414 12l4.293-4.293zm7.414 11.414L21.414 12l-5.707-5.707-1.414 1.414L18.586 12l-4.293 4.293z"/></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="misc-advanced/asm/">Inline Assembly</a></h3>
        <p>Write asm as regular inline code without using strings or cryptic constraints.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M11 6h2v5h-2zm0 6h2v2h-2z"/><path d="M20 2H4c-1.103 0-2 .897-2 2v18l5.333-4H20c1.103 0 2-.897 2-2V4c0-1.103-.897-2-2-2zm0 14H6.667L4 18V4h16v12z"/></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="language-common/optionals-essential/">Zero Overhead Errors</a></h3>
        <p>Error handling that combines the best parts of "Result" errors with the easy use of exceptions and integrates seamlessly with C.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M6.787 7h10.426c-.108-.158-.201-.331-.318-.481l2.813-2.812-1.414-1.414-2.846 2.846a6.575 6.575 0 0 0-.723-.454 5.778 5.778 0 0 0-5.45 0c-.25.132-.488.287-.722.453L5.707 2.293 4.293 3.707l2.813 2.812c-.118.151-.21.323-.319.481zM5.756 9H2v2h2.307c-.065.495-.107.997-.107 1.5 0 .507.042 1.013.107 1.511H2v2h2.753c.013.039.021.08.034.118.188.555.421 1.093.695 1.6.044.081.095.155.141.234l-2.33 2.33 1.414 1.414 2.11-2.111a7.477 7.477 0 0 0 2.068 1.619c.479.253.982.449 1.496.58.204.052.411.085.618.118V16h2v5.914a6.23 6.23 0 0 0 .618-.118 6.812 6.812 0 0 0 1.496-.58c.465-.246.914-.55 1.333-.904.258-.218.5-.462.734-.716l2.111 2.111 1.414-1.414-2.33-2.33c.047-.08.098-.155.142-.236.273-.505.507-1.043.694-1.599.013-.039.021-.079.034-.118H22v-2h-2.308c.065-.499.107-1.004.107-1.511 0 -.503-.042-1.005-.106-1.5H22V9H5.756z"></path></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="misc-advanced/debugging/">Debug with safety checks</a></h3>
        <p>Feel confident in your code's correctness: in debug mode the compiler inserts extensive runtime bounds checks and value checks, which together with contracts will let you catch bugs early.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M22 8a.76.76 0 0 0 0-.21v-.08a.77.77 0 0 0-.07-.16.35.35 0 0 0-.05-.08l-.1-.13-.08-.06-.12-.09-9-5a1 1 0 0 0-1 0l-9 5-.09.07-.11.08a.41.41 0 0 0-.07.11.39.39 0 0 0-.08.1.59.59 0 0 0-.06.14.3.3 0 0 0 0 .1A.76.76 0 0 0 2 8v8a1 1 0 0 0 .52.87l9 5a.75.75 0 0 0 .13.06h.1a1.06 1.06 0 0 0 .5 0h.1l.14-.06 9-5A1 1 0 0 0 22 16V8zm-10 3.87L5.06 8l2.76-1.52 6.83 3.9zm0-7.72L18.94 8 16.7 9.25 9.87 5.34zM4 9.7l7 3.92v5.68l-7-3.89zm9 9.6v-5.68l3-1.68V15l2-1v-3.18l2-1.11v5.7z"/></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="generic-programming/generics/">Generic modules</a></h3>
        <p>C3 generic modules offer superior simplicity and clarity for creating generic types.</p>
      </div>
    </div>
    <div class="lp-grid-feature">
      <div class="lp-grid-feature-icon">
        <svg xmlns="http://www.w3.org/2000/svg" width="54" height="54" viewBox="0 0 24 24"><path d="M21 5c0-1.103-.897-2-2-2H5c-1.103 0-2 .897-2 2v14c0 1.103.897 2 2 2h14c1.103 0 2-.897 2-2V5zM5 19V5h14l.002 14H5z"/><path d="M7 7h1.998v2H7zm4 0h6v2h-6zm-4 4h1.998v2H7zm4 0h6v2h-6zm-4 4h1.998v2H7zm4 0h6v2h-6z"/></svg>
      </div>
      <div class="lp-feature-content">
        <h3><a href="misc-advanced/debugging/">Detailed stacktraces</a></h3>
        <p>No more anonymous "segmentation fault" errors: the C3 standard library enables detailed stacktraces out of the box for your debug builds.</p>
      </div>
    </div>
  </div>
</div>

<hr style="height: 2px; margin: 1.3rem auto 0 auto; background-color: var(--md-default-fg-color--lightest); border: none;">

<div class="lp-max-w" style="text-align: center;">
  <h2 style="font-size: 2.25rem; font-weight: 700; color: var(--md-default-fg-color); margin: 0.6em 0 0.64em;"><span class="lp-gradient-text">Get</span> Started</h2>

  <div class="lp-get-started-grid" style="margin-top: 0;">
    <a href="getting-started/prebuilt-binaries/" class="lp-card">
      <div class="lp-card-icon">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="96" height="96"><path fill="currentColor" d="M5 20h14v-2H5m14-9h-4V3H9v6H5l7 7z"/></svg>
      </div>
      <h3 class="lp-card-title">Download</h3>
      <p class="lp-card-description">Install the C3 compiler for Windows, Mac and Linux.</p>
    </a>

    <a href="getting-started/introduction/" class="lp-card">
      <div class="lp-card-icon">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="96" height="96"><path fill="currentColor" d="M12 3 1 9l11 6 9-4.91V17h2V9M5 13.18v4L12 21l7-3.82v-4L12 17z"/></svg>
      </div>
      <h3 class="lp-card-title">Learn</h3>
      <p class="lp-card-description">Check out the C3 manual to start programming with C3.</p>
    </a>

    <a href="get-involved/" class="lp-card">
      <div class="lp-card-icon">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="96" height="96"><path fill="currentColor" d="M17 12V3a1 1 0 0 0-1-1H3a1 1 0 0 0-1 1v14l4-4h10a1 1 0 0 0 1-1m4-6h-2v9H6v2a1 1 0 0 0 1 1h11l4 4V7a1 1 0 0 0-1-1"/></svg>
      </div>
      <h3 class="lp-card-title">Engage</h3>
      <p class="lp-card-description">Help us improve C3 by being a part of the community.</p>
    </a>
  </div>
</div>

<section class="lp-max-w lp-editors">
  <h2>Use C3 in your Editor</h2>
  <div class="lp-editor-grid">
      <a class="lp-editor-tile" href="getting-started/editors/#vs-code">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M17 16.47V7.39l-6 4.54M2.22 9.19a.86.86 0 0 1-.02-1.15l1.2-1.11c.2-.18.69-.26 1.05 0l3.42 2.61 7.93-7.25c.32-.32.87-.45 1.5-.12l4 1.91c.36.21.7.54.7 1.15v13.5c0 .4-.29.83-.6 1l-4.4 2.1c-.32.13-.92.01-1.13-.2l-8.02-7.3-3.4 2.6c-.38.26-.85.19-1.05 0l-1.2-1.1c-.32-.33-.28-.87.05-1.2l3-2.7"/></svg>
        <span>VS Code</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/#neovim">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M2.214 4.954v13.615L7.655 24V10.314L3.312 3.845zm4.999 17.98-4.557-4.548V5.136l.59-.596 3.967 5.908v12.485zm14.573-4.457-.862.937-4.24-6.376V0l5.068 5.092zM7.431.001l12.998 19.835-3.637 3.637L3.787 3.683 7.43 0z"/></svg>
        <span>Neovim</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/#zed">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M2.25 1.5a.75.75 0 0 0-.75.75v16.5H0V2.25A2.25 2.25 0 0 1 2.25 0h20.095c1.002 0 1.504 1.212.795 1.92L10.764 14.298h3.486V12.75h1.5v1.922a1.125 1.125 0 0 1-1.125 1.125H9.264l-2.578 2.578h11.689V9h1.5v9.375a1.5 1.5 0 0 1-1.5 1.5H5.185L2.562 22.5H21.75a.75.75 0 0 0 .75-.75V5.25H24v16.5A2.25 2.25 0 0 1 21.75 24H1.655C.653 24 .151 22.788.86 22.08L13.19 9.75H9.75v1.5h-1.5V9.375A1.125 1.125 0 0 1 9.375 8.25h5.314l2.625-2.625H5.625V15h-1.5V5.625a1.5 1.5 0 0 1 1.5-1.5h13.19L21.438 1.5z"/></svg>
        <span>Zed</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/#helix">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12.968 4.97 4.364 0v3.55c0 .449.239.863.627 1.087l4.276 2.47zm5.339 3.083-3.7 2.138 4.86 2.807c.11-.19.17-.407.17-.633V9.552c0-.452-.241-.87-.633-1.096zm1.33 12.397c0-.449-.24-.863-.627-1.087l-4.253-2.456-3.7 2.137L19.637 24zm-13.92-4.49 3.7-2.137c-2.703-1.562-4.884-2.82-4.884-2.82a1.26 1.26 0 0 0-.17.632v2.813c0 .452.242.87.634 1.096zm-.287-1.252a.93.93 0 0 1 .343-.342l12.455-7.194-.01.007.786-.455c.392-.226.633-.643.633-1.096V2.815c0-.452-.241-.87-.633-1.096l-.765-.442a.944.944 0 0 1-.005 1.617l-.006.004-13.231 7.641a1.26 1.26 0 0 0-.633 1.096v2.813c0 .453.24.87.633 1.096l.72.416h.002a.944.944 0 0 1-.29-1.252m12.873-6.652a.945.945 0 0 1-.07 1.575l-.005.004-13.231 7.641a1.26 1.26 0 0 0-.633 1.096v2.813c0 .452.24.87.633 1.096l.765.442a.945.945 0 0 1 .01-1.62l12.456-7.194-.01.006.786-.454c.392-.226.633-.644.633-1.096V9.552c0-.453-.241-.87-.633-1.096l-.697-.403z"/></svg>
        <span>Helix</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/#kate">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48"><mask id="k"><g transform="matrix(.35834457 0 0 .35834465 -14.588903 -53.834451)"><circle cx="107.68657" cy="217.20557" r="55.812187" fill="#fff"/><g transform="matrix(4.5475751 0 0 4.6489837 -203.94378 -313.78768)" fill="#000"><path d="m65.428762 109.91943c-.79474-2.58086-5.285936-1.9546-6.036655-2.01063.842596-.40914 1.604061-.74639 3.341118-1.97728 3.346321-2.37122 6.889189-1.85409 8.663362-.91242-4.85033.18036-3.926305 2.76518-3.211896 4.12714-.908518.25814-2.342683.64782-2.755929.77319z"/><path d="m77.401381 106.36805c-1.746608 2.25673-4.650524 5.30573-7.828693 5.70736-3.17817.40163-6.208039-.0433-6.909882 2.27202-.64633 2.1322 1.626883 4.12293 3.984589 3.64314 2.518769-.51257 1.974803-3.30514.597137-5.20681 1.046467-.0587.851808-.0435 2.626388-.131 2.645109 2.20549 3.521857 2.8343 8.143023 6.05209-3.561162-.36484-4.857257-.69982-7.41144-2.19429.661668 1.62462 2.075907 5.31186 2.382248 8.17285-1.47315-2.07065-2.031632-2.83161-4.314667-4.32544-2.924418-1.9135-5.29286-1.97828-6.663677-4.79745-1.367857-2.81308.442686-4.83945 3.682518-5.71701 4.629957-1.2541 8.619281-2.4431 11.712456-3.47546z"/><path d="m67.244532 112.78376c1.046467-.0587.851808-.0435 2.626388-.131 2.645109 2.20549 3.521857 2.8343 8.143023 6.05209-4.644893-.32503-8.159344-1.66506-10.769411-5.92109z"/><path d="m77.401381 106.36805c-1.746608 2.25673-4.650524 5.30573-7.828693 5.70736-3.17817.40163-6.208039-.0433-6.909882 2.27202-.64633 2.1322 1.626883 4.12293 3.984589 3.64314 2.518769-.51257 1.974803-3.30514.597137-5.20681 1.046467-.0587.851808-.0435 2.626388-.131 2.645109 2.20549 3.521857 2.8343 8.143023 6.05209-3.561162-.36484-4.857257-.69982-7.41144-2.19429.661668 1.62462 2.075907 5.31186 2.382248 8.17285-1.47315-2.07065-2.031632-2.83161-4.314667-4.32544-2.924418-1.9135-5.29286-1.97828-6.663677-4.79745-1.367857-2.81308.442686-4.83945 3.682518-5.71701 4.629957-1.2541 8.619281-2.4431 11.712456-3.47546z"/><path d="m67.244532 112.78376c1.046467-.0587.851808-.0435 2.626388-.131 2.645109 2.20549 3.521857 2.8343 8.143023 6.05209-4.644893-.32503-8.159344-1.66506-10.769411-5.92109z"/><path d="m59.392107 107.9088c.842596-.40914 1.604061-.74639 3.341118-1.97728 3.346321-2.37122 6.889189-1.85409 8.663362-.91242-4.85033.18036-4.225378 1.1257-4.243278 1.86679-3.222572-.66446-4.163494.2396-7.761202 1.02291z"/><path d="m71.396587 105.0191c-4.85033.18036-3.926305 2.76518-3.211896 4.12714-.566006.16082-1.179475.34403-1.936109.53991-3.052938-5.32116 2.656266-6.01341 5.148005-4.66705z"/><path d="m62.879799 116.88614c-2.373486-2.98949-1.93525-5.72962 2.712379-7.1533 4.586439-1.40494 8.716028-2.33243 11.809203-3.36479-8.347338 3.11114-18.799839 5.18999-14.521582 10.51809z"/></g></g></mask><rect width="48" height="48" fill="currentColor" mask="url(#k)"/></svg>
        <span>Kate</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/#micro">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 103.2 103.2"><path fill="currentColor" d="M 51.6,0 C 23.1,0 0,23.1 0,51.6 c 0,28.5 23.1,51.6 51.6,51.6 28.5,0 51.6,-23.1 51.6,-51.6 C 103.2,23.1 80.1,0 51.6,0 Z m 24.5,58.6 c -0.5,2 -1.3,3.6 -2.4,4.9 -1,1.3 -2,2.1 -3.1,2.5 -1.1,0.4 -2.2,0.6 -3.4,0.6 -1.2,0 -2.2,-0.2 -3,-0.7 C 63.4,65.5 62.8,64.8 62.3,64 61.8,63.2 61.5,62.2 61.3,61.1 61.1,60 61,58.8 61,57.5 c 0,-0.5 0,-1 0.1,-1.7 0.1,-0.7 0.2,-1.6 0.3,-1.6 l -0.2,0 c -1.6,4 -3.8,6.9 -6.6,9.2 -2.8,2.3 -5.9,3.4 -9.3,3.4 -2.3,0 -4.2,-0.9 -5.5,-2.6 -1.4,-1.7 -2.1,-4.3 -2.1,-7.7 0,-0.5 0,-1 0.1,-1.6 0.1,-0.5 0.1,-0.7 0.2,-1.7 l -0.7,0 c -0.9,2 -1.7,4.8 -2.3,7.3 -0.6,2.5 -1.1,4.8 -1.4,6.9 -0.4,2.1 -0.6,4 -0.8,5.6 -0.2,1.6 -0.3,2.7 -0.4,3.3 0.1,0.5 0.2,1 0.3,1.6 0.2,0.6 0.3,1.2 0.5,1.7 0.2,0.5 0.3,1.1 0.4,1.6 0.1,0.5 0.2,0.9 0.2,1.2 0,1.4 -0.3,2.5 -0.9,3.2 -0.6,0.7 -1.3,1.1 -2,1.1 -0.9,0 -1.7,-0.3 -2.3,-0.8 -0.7,-0.6 -1,-1.5 -1,-2.7 0,-1.7 0.3,-3.9 0.9,-6.5 0.6,-2.6 1.5,-5.9 2.6,-9.8 0.6,-1.8 1.1,-3.6 1.7,-5.4 0.6,-1.8 1.1,-3.5 1.6,-5 0.5,-1.5 0.9,-2.9 1.3,-4.1 0.4,-1.2 0.6,-2.1 0.7,-2.8 0.1,-0.3 0.2,-1 0.3,-2 0.1,-1 0.2,-2.1 0.4,-3.4 0.2,-1.3 0.3,-2.7 0.5,-4.1 0.2,-1.5 0.4,-2.8 0.5,-4 0.2,-0.9 0.3,-1.9 0.5,-3 0.2,-1.1 0.5,-2.2 0.9,-3.1 0.4,-1 1,-1.8 1.7,-2.5 0.7,-0.7 1.6,-1 2.7,-1 1.2,0 2,0.4 2.4,1.1 0.4,0.7 0.6,1.6 0.5,2.6 -0.1,1 -0.2,2.1 -0.5,3.2 -0.3,1.1 -0.6,2.1 -0.9,2.9 -0.8,2.5 -1.6,4.8 -2.5,6.7 -0.9,1.9 -1.7,4 -2.4,6.2 -0.6,1.5 -0.8,2.9 -0.8,4.1 0,2.2 0.7,3.8 2,5 1.4,1.2 3,1.7 4.9,1.7 1.5,0 3,-0.5 4.4,-1.6 1.4,-1.1 2.7,-2.4 3.9,-3.9 1.2,-1.5 2.2,-3.1 3,-4.9 0.8,-1.7 1.4,-3.3 1.8,-4.6 0.1,-0.2 0.2,-0.6 0.3,-1.4 0.2,-0.8 0.3,-1.7 0.5,-2.7 0.2,-1 0.4,-2 0.6,-3.1 0.2,-1.1 0.4,-2 0.5,-2.7 0.2,-0.8 0.3,-1.6 0.5,-2.6 0.2,-1 0.5,-1.9 0.9,-2.8 0.4,-0.9 1,-1.6 1.6,-2.2 0.7,-0.6 1.5,-0.9 2.6,-0.9 1.3,0 2.1,0.4 2.6,1.1 0.4,0.7 0.6,1.6 0.6,2.6 -0.1,1 -0.2,2 -0.5,3 -0.3,1 -0.5,1.8 -0.7,2.4 -0.8,2.5 -1.6,4.7 -2.4,6.7 -0.8,2 -1.5,3.8 -2.2,5.2 -0.6,1.5 -1.1,2.6 -1.5,3.5 -0.4,0.9 -0.6,1.5 -0.6,1.8 0,2.6 0.6,4.5 1.7,5.6 1.1,1.1 2.3,1.7 3.6,1.7 2.2,0 3.9,-0.7 5.2,-2 1.3,-1.4 2.3,-3.9 2.9,-6.9 l 0.8,0 c 0.2,2.9 -0.1,5.3 -0.6,7.3 z"/></svg>
        <span>Micro</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/#vim">
        <svg width="40" height="40" fill="currentColor" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M24 11.986h-.027l-4.318-4.318 4.303-4.414V1.461l-.649-.648h-8.198l-.66.605v1.045L12.015.027V0L12 .014 11.986 0v.027l-1.29 1.291-.538-.539H2.035l-.638.692v1.885l.616.616h.72v5.31L.027 11.987H0L.014 12 0 12.014h.027l2.706 2.706v6.467l.907.523h2.322l1.857-1.904 4.166 4.166V24l.015-.014.014.014v-.028l2.51-2.509h.485c.111 0 .211-.07.25-.179l.146-.426a.26.26 0 0 0-.037-.239l1.462-1.462-.612 1.962a.265.265 0 0 0 .255.344h1.824a.27.27 0 0 0 .243-.163l.165-.394a.27.27 0 0 0-.247-.365h-.075l.84-2.644h1.232l-1.016 3.221a.266.266 0 0 0 .255.344h2.002c.11 0 .207-.066.248-.17l.164-.428a.266.266 0 0 0-.249-.358h-.145l1.131-3.673a.26.26 0 0 0-.039-.24l-.375-.504-.003-.005a.27.27 0 0 0-.209-.102h-1.436a.27.27 0 0 0-.19.081l-.4.439h-.624l-.042-.046 4.445-4.445H24L23.986 12zM9.838 21.139l1.579-4.509h-.501l.297-.304h1.659l-1.563 4.555h.623l-.079.258zm3.695-7.516.15.151-.269.922-.225.226h-.969l-.181-.181.311-.871.288-.247zM5.59 20.829H3.877l-.262-.15V3.091H2.379l-.1-.1V1.815l.143-.154h7.371l.213.214v1.108l-.142.173H8.785v8.688l8.807-8.688h-2.086l-.175-.188V1.805l.121-.111h7.49l.132.133v1.07L12.979 13.25h-.373q-.022-.001-.042.001l-.02.003a.26.26 0 0 0-.119.06l-.343.295-.004.003a.3.3 0 0 0-.073.111l-.296.83zm14.768-3.952.474-.519h1.334l.309.415-1.265 4.107h.493l-.08.209H19.84l1.124-3.564h-2.015l-1.077 3.391h.424l-.073.174h-1.605l1.107-3.548h-2.096l-1.062 3.339h.436l-.072.209H13.27l1.514-4.46h-.586l.091-.271h1.65l.519.537h.906l.491-.554h1.061l.489.535z"/></svg>
        <span>Vim</span>
      </a>
      <a class="lp-editor-tile" href="getting-started/editors/">
        <svg width="40" height="40" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><circle cx="5" cy="12" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="19" cy="12" r="2"/></svg>
        <span>More</span>
      </a>
  </div>
</section>

<div class="lp-max-w" style="text-align: center; margin-top: 2rem;">
  <div style="padding: 2rem; border-top: 1px solid var(--md-default-fg-color--lightest);">
    <p style="font-size: 0.875rem; color: var(--md-default-fg-color--light); margin: 0 0 1rem 0; text-transform: uppercase; letter-spacing: 0.05em; font-weight: 600;">Platinum Sponsor</p>
    <a href="https://github.com/konimarti" style="display: inline-flex; align-items: center; gap: 0.75rem; text-decoration: none; color: var(--md-primary-fg-color); font-weight: 600; transition: opacity 0.2s;">
      <img src="https://github.com/konimarti.png" alt="konimarti" style="width: 48px; height: 48px; border-radius: 50%; display: block;">
      <span>konimarti</span>
    </a>
  </div>
</div>

<script>
	function setupDownloads() {
		var mainBtn = document.getElementById("main-download-btn");
		if (!mainBtn) return;

		var os = "Linux";
		var userAgent = window.navigator.userAgent;
		if (userAgent.indexOf("Win") !== -1) os = "Windows";
		if (userAgent.indexOf("Mac") !== -1) os = "macOS";

		var links = {
			Windows: "https://github.com/c3lang/c3c/releases/latest/download/c3-windows.zip",
			macOS:   "https://github.com/c3lang/c3c/releases/latest/download/c3-macos.zip",
			Linux:   "https://github.com/c3lang/c3c/releases/latest/download/c3-linux-static.tar.gz",
		};

		document.getElementById("os-name").innerText = os;
		mainBtn.href = links[os];

		var guides = {
			Windows: "getting-started/prebuilt-binaries/#installing-on-windows",
			macOS:   "getting-started/prebuilt-binaries/#installing-on-mac-arm64",
			Linux:   "getting-started/prebuilt-binaries/#installing-on-linux",
		};
		var guide = document.getElementById("install-guide-link");
		if (guide) guide.href = guides[os];
	}

	// MkDocs Material specific event for instant navigation
	if (typeof document$ !== "undefined") {
		document$.subscribe(function () {
			setupDownloads();
		});
	} else {
		window.addEventListener("DOMContentLoaded", setupDownloads);
	}
</script>