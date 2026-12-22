# Staybnb

A full-stack accommodation booking application for discovering places to stay. Staybnb brings property search, listing details, reviews, and reservations into a responsive guest experience, with a separate hosting area for managing activity.

[**Explore the live site →**](https://staybnb-backend-t1tb.onrender.com/stay) · [**Download the short demo (WebM) →**](https://github.com/rinshariana/staybnb/raw/refs/heads/main/assets/staybnb-demo.webm)

## Preview

### Explore stays

![Staybnb listing page showing search and accommodation cards](assets/staybnb-listings.png)

### View a property

![Staybnb property page showing the photo gallery and reservation panel](assets/staybnb-details.png)

## What the application does

- **Discover stays:** Browse accommodation cards with photos, ratings, location, capacity, dates, and total price. Search by destination, dates, and guest count.
- **Explore details:** Open a listing to view its photo gallery, amenities, host information, reviews, and reservation panel.
- **Manage stays and trips:** The application includes authentication, booking flows, and hosting pages backed by a dedicated API.
- **Stay in sync:** The frontend uses shared application state and communicates with the backend through HTTP and Socket.IO.

## Technology

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite, React Router, Redux, CSS |
| Backend | Node.js, Express, MongoDB, Socket.IO |
| Media | Cloudinary image uploads |

The frontend and backend are maintained in separate repositories. This repository is the portfolio overview and contains the project presentation assets.

## Source code

- [Frontend repository](https://github.com/noykatzav/staybnb-frontend)
- [Backend repository](https://github.com/noykatzav/staybnb-backend)

## Try it

Open the [live application](https://staybnb-backend-t1tb.onrender.com/stay), browse the available homes, and select a listing to see its photos, details, reviews, and reservation options.
