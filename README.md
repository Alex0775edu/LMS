# EduNexus LMS — Front End

A responsive multi-page front end for a learning management system: landing page, about, login, sign-up, join and contact screens.

Built with plain HTML5, CSS3, Bootstrap 5 (CDN), vanilla JavaScript and AOS scroll animations. There is no build step and no backend here — this is the UI layer of the Dhurandhar LMS project. The PHP + MySQL backend lives in [MAIN_LMS](https://github.com/Alex0775edu/MAIN_LMS).

## Pages

| File | Screen |
| --- | --- |
| `index.html` | Landing page: hero, feature sections, testimonials, newsletter |
| `about.html` | About the platform and team |
| `login.html` | Login form |
| `signUp.html` | Registration form |
| `join.html` | Instructor / partner sign-up |
| `contact.html` | Contact form |

## Tech stack

- HTML5 + CSS3 (`style.css`)
- Bootstrap 5 via CDN
- Vanilla JavaScript (`script.js`): sticky navbar, scroll-to-top, AOS init
- Font Awesome 6 icons, Poppins font, AOS animations

## Run locally

```bash
git clone https://github.com/Alex0775edu/LMS.git
cd LMS
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly in a browser also works.

## Notes

- Front end only: the login and sign-up forms are static markup and need the PHP backend to do anything.
- Page titles carry two working names (EduNexus and Dhurandhar) left over from earlier iterations.

---

## Author

**Aditya Kumar** — Computer Science student and founder of SkillSum Innovations.

- GitHub: [@Alex0775edu](https://github.com/Alex0775edu)
- LinkedIn: [aditya-kumar-cse](https://www.linkedin.com/in/aditya-kumar-cse/)
- Email: aaditya0775@gmail.com
- Website: [skillsum.in](https://skillsum.in)
