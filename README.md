<div align="center">

# FoodShare

**Secure food redistribution platform**

Connects food donors with charities so surplus food reaches people who need it, with role-based access and security built into every step.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Single file](https://img.shields.io/badge/Single_file-no_build_step-13A077)

[Features](#features) · [Try it](#try-it) · [Security](#security-features) · [How it is built](#how-it-is-built)

<br>

<img src="screenshots/home.jpg" alt="FoodShare home page: 'Turn surplus food into someone's next meal', with buttons to start donating or sign in, and impact numbers below" width="100%">

</div>

---

## About

Restaurants, shops and households throw away good food every day, while charities struggle to find enough of it. **FoodShare** puts both sides on one platform. Donors list surplus food, charities request it, and administrators keep the whole process safe and accountable.

This repository holds the **front-end prototype**: the complete interface in a single HTML file. All data is saved in the browser, so the app runs without a server or database.

FoodShare is a team project.


## How it works

<p align="center">
  <img src="screenshots/how-it-works.gif" width="100%" alt="Animated 3D walkthrough: a restaurant lists surplus food on FoodShare, a charity requests it, the donor accepts, the charity van collects the food and delivers meals, and the admin sees every step in the audit log.">
  <br><sub>A restaurant lists food → a charity requests it → the donor accepts → the charity collects it → admins follow it in the audit log.</sub>
</p>

---

## Features

**Three roles**

| Role | What they can do |
|---|---|
| Donor | List food with quantity, location and expiry time, edit or remove listings, accept or reject requests, and see their donation history |
| Charity | Browse available food, request it, track request status and cancel requests |
| Administrator | Manage users, donations, requests and money donations, view analytics, read the security log and export data |

**Food donations**
- Listings show how long each item has left before it expires
- Requests move through *pending*, *accepted* and *rejected*, and listings move from *pending* to *collected*

**Money donations**
- Members can donate money to FoodShare through bKash, Nagad, Rocket or card (simulated in the prototype)
- Administrators confirm or reject donations, send funds to charities and export the records as CSV

**Account and profile**
- Profile editing, password change and account deletion
- A security page with a personal security score and tips for improving it

---

## Try it

No installation is needed.

1. Download or clone the repository:

   ```bash
   git clone https://github.com/Mohaimenur007/MYPROJECT.git
   ```

2. Open **`foodshare-secure.html`** in any modern browser.

The first time it opens, FoodShare adds sample donations and these demo accounts:

| Role | Email | Password |
|---|---|---|
| Donor | `donor@test.com` | `Test@1234` |
| Charity | `charity@test.com` | `Test@1234` |
| Administrator | `admin@foodshare.com` | `Admin@9999` |

After signing in, FoodShare asks for a 6-digit verification code. In the prototype the code is shown on screen, because there is no email service.

> [!NOTE]
> Data is stored in your browser's local storage, so it stays on your computer. Clearing the site data resets FoodShare to the demo state.

---

## Security features

| Feature | How it works in FoodShare |
|---|---|
| Strong passwords | At least 8 characters with upper and lower case letters, numbers and symbols, with a live strength meter |
| Two-step verification | A 6-digit code after sign-in that expires after 5 minutes |
| Account lockout | 5 failed sign-ins lock the account for 15 minutes. Administrators can unlock it early. |
| Session timeout | Signs you out after 30 minutes without activity, with a warning 5 minutes before |
| Rate limiting | Up to 20 sign-ups, resets or donations per minute for each action |
| Audit log | Records sign-ins, failures, lockouts, password changes and admin actions, with filters |
| Input cleaning | Removes HTML tags from input and escapes everything before it is shown |
| Safe password reset | Shows the same message whether or not an email is registered, so accounts can't be discovered |
| Blocking | Administrators can block and unblock users |

> [!IMPORTANT]
> These features run in the browser to demonstrate the security design. A production version needs a server: passwords hashed with an algorithm such as bcrypt, verification codes sent by email or SMS, and data in a real database.

---

## How it is built

- **One file,** [`foodshare-secure.html`](foodshare-secure.html), with the HTML, CSS and JavaScript together
- **No framework and no build step:** vanilla JavaScript renders every page
- **Storage:** a small `localStorage` layer for users, donations, requests, money donations and the audit log
- **Design:** Playfair Display and Outfit from Google Fonts, and a green palette defined with CSS variables
- **Responsive** layout for phones and desktops

---

## Goals

- Reduce food waste by matching surplus food with people who need it
- Support charities with a simple, reliable way to request food
- Show how security can be designed into a web application from the start

---

## License

**All rights reserved.** © 2026 Mohaimenur Rahman Mahin. You are welcome to view this repository, but you need my written permission to copy, download for reuse, modify or share any part of it. To ask, email [mohaimenurrahmanmahin6883@gmail.com](mailto:mohaimenurrahmanmahin6883@gmail.com). See [LICENSE](LICENSE) for the full terms.

<div align="center">
<br>
<sub>FoodShare · team project · Bangladesh</sub>
</div>
