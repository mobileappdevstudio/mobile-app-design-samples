# Mobile app design samples

Eight app screens for eight kinds of app, with notes on what each screen has to do well and what sits behind it.

All names, prices and data are fictional. These are design samples by our team, not client projects or apps you can download.

| For customers | For teams at work |
|---|---|
| [Food delivery](#1-food-delivery) | [Delivery driver](#7-delivery-driver) |
| [Cafe ordering and rewards](#2-cafe-ordering-and-rewards) | [Inventory](#8-inventory) |
| [Fitness](#3-fitness) | |
| [Telehealth](#4-telehealth) | |
| [E-learning](#5-e-learning) | |
| [Real estate](#6-real-estate) | |

## Start with the first screen

People decide quickly whether an app is worth keeping. So for each design we ask one question: **what did this person open the app to do?** The answer gets the most space, and everything else moves to a tab or a later screen.

# Apps for customers

## 1. Food delivery

The person is hungry and hasn't decided what to eat.

<img src="images/food-delivery.png" width="300" alt="Food delivery app with a search box, food categories and popular restaurants">

The delivery address comes first, because it decides which restaurants can be shown. Search is next for people who know what they want, and categories help those who don't. Each restaurant shows its rating, delivery time and delivery cost, so people can compare without opening every one.

**Behind the screen:** restaurant menus and opening hours, a basket, payments, live order status and a separate view where restaurants accept orders.

## 2. Cafe ordering and rewards

The person orders the same thing most mornings and doesn't want to queue.

<img src="images/cafe-ordering.png" width="300" alt="Cafe app with a pickup time, rewards card, order list and total">

The pickup time is at the top, since that's what a regular customer is checking. The rewards card shows progress and says exactly what is left: "2 more for a free drink". Tax is listed before the total, so the price at the end isn't a surprise.

**Behind the screen:** a menu the cafe can edit, pickup times that match how busy the kitchen is, payments, refunds and a rewards balance.

## 3. Fitness

The person wants to know how today is going and what to do next.

<img src="images/fitness.png" width="300" alt="Fitness app in dark mode with activity rings, steps, heart rate and the next workout">

Three rings give the answer at a glance, before any numbers are read. The next workout has the only bright button, with its length and number of exercises shown, so it's easy to decide whether there's time. The dark background suits early mornings and dim gyms.

**Behind the screen:** permission to read health data from the phone or watch, workout plans, progress over time and a clear privacy policy.

## 4. Telehealth

The person may be unwell, and may not be confident with technology.

<img src="images/telehealth.png" width="300" alt="Telehealth app with an upcoming video appointment, specialties and doctors">

The next appointment is the largest item, with the doctor's name, the time and the fact that it's a video call. Specialties use a picture and a word together, because medical terms aren't familiar to everyone. The text is large and there are few choices on the screen.

**Behind the screen:** doctors' calendars, secure video, reminders and careful handling of health records. The rules differ by country, so they need checking before development starts.

## 5. E-learning

The person has ten spare minutes and wants to carry on where they stopped.

<img src="images/e-learning.png" width="300" alt="E-learning app with course progress and today's lessons">

"Continue course" is at the top with the lesson number and progress, so there's nothing to look for. Today's lessons show how long each one takes. The day streak is small: it encourages people without becoming the reason to open the app.

**Behind the screen:** video that plays on slow connections, saved progress across devices, quizzes and a way for teachers to add lessons.

## 6. Real estate

The person is comparing homes and wants to rule them in or out quickly.

<img src="images/real-estate.png" width="300" alt="Real estate app listing with price, bedrooms, bathrooms and a schedule a tour button">

The photo, price, address, bedrooms, bathrooms and size all fit on one screen. **Schedule a tour** stays at the bottom while the person scrolls, with a chat button beside it for smaller questions. The heart saves a home for later.

**Behind the screen:** listings that stay up to date, search by map, saved homes with price alerts and a calendar for tours.

# Apps for teams at work

Work apps have a different test. People use them many times a day, sometimes outdoors, with gloves or with one hand. Speed matters more than decoration.

## 7. Delivery driver

The driver needs the next stop, not the whole plan.

<img src="images/delivery-driver.png" width="300" alt="Driver app with a route map and a list of delivery stops">

Each stop has a number and a color: green for delivered, blue for next and grey for later. "3 of 9 stops" shows how much of the day is left. The next stop is highlighted and gives the travel time, so the driver can read it in a glance while parked.

**Behind the screen:** route planning, directions, proof of delivery with a photo or signature, and saving work when there's no signal.

## 8. Inventory

The person is standing in an aisle, holding a phone in one hand and a box in the other.

<img src="images/inventory.png" width="300" alt="Inventory app after a barcode scan, with stock numbers and a low stock warning">

Scanning replaces typing. After each scan the app confirms the item and the quantity, so mistakes are caught straight away. Bin numbers show where each item belongs, and a low count changes color and says "low stock", so the warning doesn't depend on color alone.

**Behind the screen:** a product list, barcode scanning, counts that stay correct when two people work at once, and reports for the office.

# What to decide before building an app

These questions affect the cost and schedule more than the look of the screens:

- [ ] Which single task must the first version do well?
- [ ] Does it need iPhone, Android or both on day one?
- [ ] Must it work without an internet connection?
- [ ] Will people pay inside the app?
- [ ] Who will update the content, and from where?
- [ ] What private data will it hold, and which rules apply?

If a list of features feels long, keep only what the first task needs. The rest can wait until real people have used the app.

---

Designed by Mobile App Dev Studio. If you have an app in mind, see our [mobile app development](https://mobileappdevstudio.com/mobile-app-development/) page. You're welcome to learn from these designs, but please ask before copying them.

See also: [Website design samples](https://github.com/mobileappdevstudio/website-design-samples)
