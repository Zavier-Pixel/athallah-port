/**
 * Athaa Pastel - Main Interactive Script (Vanilla JS)
 * Liquid Glass Specular Sheen, Typing Effect, Filter, Theme Toggle & Scroll Reveal.
 */
(function () {
	'use strict';

	document.addEventListener('DOMContentLoaded', function () {
		initThemeToggle();
		initStickyHeader();
		initMobileMenu();
		initSpecularSheen();
		initTypingEffect();
		initScrollReveal();
		initSkillFilter();
		initBackToTop();
		initSmoothAnchors();
		initCopyEmailToast();
	});

	/**
	 * 1. Toggle Light Mode <-> Dark Mode (localStorage + SVG icons)
	 */
	function initThemeToggle() {
		var btn = document.getElementById('ap-theme-toggle');
		var label = document.getElementById('ap-theme-label');
		var root = document.documentElement;
		var storageKey = 'athaa_theme_mode';

		if (!btn) {
			return;
		}

		function applyUI(theme) {
			var isDark = theme === 'dark';
			root.setAttribute('data-theme', isDark ? 'dark' : 'light');
			btn.setAttribute('aria-pressed', isDark ? 'true' : 'false');
			if (label) {
				label.textContent = isDark ? 'Light Mode' : 'Dark Mode';
			}
		}

		applyUI(root.getAttribute('data-theme') || 'light');

		btn.addEventListener('click', function () {
			var next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
			applyUI(next);
			try {
				localStorage.setItem(storageKey, next);
			} catch (e) {
				// Abaikan jika storage diblokir
			}
		});
	}

	/**
	 * 2. Header Sticky Liquid Glass saat di-scroll
	 */
	function initStickyHeader() {
		var header = document.getElementById('ap-header');
		if (!header) {
			return;
		}

		function onScroll() {
			if (window.scrollY > 20) {
				header.classList.add('is-scrolled');
			} else {
				header.classList.remove('is-scrolled');
			}
		}

		onScroll();
		window.addEventListener('scroll', onScroll, { passive: true });
	}

	/**
	 * 3. Menu Hamburger di HP
	 */
	function initMobileMenu() {
		var hamburger = document.getElementById('ap-hamburger');
		var nav = document.getElementById('ap-nav');

		if (!hamburger || !nav) {
			return;
		}

		function closeMenu() {
			nav.classList.remove('is-open');
			hamburger.setAttribute('aria-expanded', 'false');
		}

		hamburger.addEventListener('click', function () {
			var isOpen = nav.classList.toggle('is-open');
			hamburger.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
		});

		nav.querySelectorAll('a').forEach(function (link) {
			link.addEventListener('click', closeMenu);
		});

		document.addEventListener('keydown', function (e) {
			if (e.key === 'Escape') {
				closeMenu();
			}
		});

		document.addEventListener('click', function (e) {
			if (!nav.contains(e.target) && !hamburger.contains(e.target)) {
				closeMenu();
			}
		});
	}

	/**
	 * 4. Mouse-Follow Specular Sheen / Kilau Cahaya pada Kartu Liquid Glass
	 */
	function initSpecularSheen() {
		var cards = document.querySelectorAll('.ap-card--interactive');
		if (!cards.length) {
			return;
		}

		cards.forEach(function (card) {
			card.addEventListener('mousemove', function (e) {
				var rect = card.getBoundingClientRect();
				var x = e.clientX - rect.left;
				var y = e.clientY - rect.top;
				card.style.setProperty('--mouse-x', x + 'px');
				card.style.setProperty('--mouse-y', y + 'px');
			});
		});
	}

	/**
	 * 5. Typing Text Effect di Hero
	 */
	function initTypingEffect() {
		var el = document.getElementById('ap-typing');
		if (!el) {
			return;
		}

		var phrases = ['Mahasiswa Sistem Informasi', 'PC Building & Troubleshooting', 'Belajar Web Dev'];
		var raw = el.getAttribute('data-phrases');
		if (raw) {
			try {
				var parsed = JSON.parse(raw);
				if (Array.isArray(parsed) && parsed.length > 0) {
					phrases = parsed;
				}
			} catch (e) {
				// Gunakan default phrases
			}
		}

		var phraseIndex = 0;
		var charIndex = phrases[0].length;
		var isDeleting = true;

		function tick() {
			var currentPhrase = phrases[phraseIndex];

			if (isDeleting) {
				charIndex--;
			} else {
				charIndex++;
			}

			el.textContent = currentPhrase.substring(0, charIndex);

			var delay = isDeleting ? 42 : 78;

			if (!isDeleting && charIndex === currentPhrase.length) {
				delay = 1750;
				isDeleting = true;
			} else if (isDeleting && charIndex === 0) {
				isDeleting = false;
				phraseIndex = (phraseIndex + 1) % phrases.length;
				delay = 360;
			}

			window.setTimeout(tick, delay);
		}

		window.setTimeout(tick, 1400);
	}

	/**
	 * 6. Scroll Reveal (Fade-up halus)
	 */
	function initScrollReveal() {
		var items = document.querySelectorAll('.ap-reveal');
		if (!items.length) {
			return;
		}

		if (!('IntersectionObserver' in window)) {
			items.forEach(function (item) {
				item.classList.add('is-visible');
			});
			return;
		}

		var observer = new IntersectionObserver(
			function (entries) {
				entries.forEach(function (entry) {
					if (entry.isIntersecting) {
						entry.target.classList.add('is-visible');
						observer.unobserve(entry.target);
					}
				});
			},
			{ threshold: 0.12, rootMargin: '0px 0px -30px 0px' }
		);

		items.forEach(function (item) {
			observer.observe(item);
		});
	}

	/**
	 * 7. Interactive Skill / Minat Filter Tabs dengan Transisi Halus
	 */
	function initSkillFilter() {
		var buttons = document.querySelectorAll('.ap-filter-btn');
		var cards = document.querySelectorAll('#ap-skills-grid .ap-skill-card');

		if (!buttons.length || !cards.length) {
			return;
		}

		buttons.forEach(function (btn) {
			btn.addEventListener('click', function () {
				var filter = btn.getAttribute('data-filter') || 'all';

				buttons.forEach(function (b) {
					b.classList.remove('is-active');
					b.setAttribute('aria-selected', 'false');
				});

				btn.classList.add('is-active');
				btn.setAttribute('aria-selected', 'true');

				cards.forEach(function (card) {
					var category = card.getAttribute('data-category');
					var shouldShow = filter === 'all' || category === filter;

					if (shouldShow) {
						card.classList.remove('is-hidden');
						card.classList.add('is-fading');
						window.requestAnimationFrame(function () {
							window.requestAnimationFrame(function () {
								card.classList.remove('is-fading');
							});
						});
					} else {
						card.classList.add('is-hidden');
					}
				});
			});
		});
	}

	/**
	 * 8. Back-to-Top Button
	 */
	function initBackToTop() {
		var btn = document.getElementById('ap-back-to-top');
		if (!btn) {
			return;
		}

		function toggleBtn() {
			if (window.scrollY > 320) {
				btn.classList.add('is-visible');
			} else {
				btn.classList.remove('is-visible');
			}
		}

		toggleBtn();
		window.addEventListener('scroll', toggleBtn, { passive: true });

		btn.addEventListener('click', function () {
			window.scrollTo({ top: 0, behavior: 'smooth' });
		});
	}

	/**
	 * 9. Smooth Scroll untuk Anchor Links
	 */
	function initSmoothAnchors() {
		document.querySelectorAll('a[href^="#"]').forEach(function (anchor) {
			anchor.addEventListener('click', function (e) {
				var targetId = anchor.getAttribute('href');
				if (!targetId || targetId === '#') {
					return;
				}
				var target = document.querySelector(targetId);
				if (target) {
					e.preventDefault();
					var offset = 90;
					var top = target.getBoundingClientRect().top + window.pageYOffset - offset;
					window.scrollTo({ top: top, behavior: 'smooth' });
				}
			});
		});
	}

	/**
	 * 10. Tombol Salin Email + Toast Notifikasi
	 */
	function initCopyEmailToast() {
		var copyButtons = document.querySelectorAll('[data-copy-email]');
		var toast = document.getElementById('ap-toast');

		if (!copyButtons.length) {
			return;
		}

		function showToast(message) {
			if (!toast) {
				return;
			}
			toast.textContent = message;
			toast.classList.add('is-shown');
			window.setTimeout(function () {
				toast.classList.remove('is-shown');
			}, 2400);
		}

		copyButtons.forEach(function (btn) {
			btn.addEventListener('click', function () {
				var email = btn.getAttribute('data-copy-email');
				if (!email) {
					return;
				}

				if (navigator.clipboard && navigator.clipboard.writeText) {
					navigator.clipboard.writeText(email).then(function () {
						showToast('Email disalin: ' + email);
					}).catch(function () {
						showToast('Email: ' + email);
					});
				} else {
					showToast('Email: ' + email);
				}
			});
		});
	}
})();
