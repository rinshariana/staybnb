# Staybnb

A full-stack accommodation booking application for discovering places to stay. Staybnb brings property search, listing details, reviews, and reservations into a responsive guest experience, with a separate hosting area for managing activity.

[**Explore the live site →**](https://staybnb-backend-t1tb.onrender.com/stay)

## Video walkthrough


https://github.com/user-attachments/assets/d5495422-a097-4577-b973-5775c64238d8

## Preview

### Explore stays on the map

![Staybnb search results for London with accommodation cards and an interactive map](assets/staybnb-map-search.png)

### View a property

![Staybnb property page showing the photo gallery and reservation panel](assets/staybnb-details.png)

## What the application does

- **Discover stays:** Browse accommodation cards with photos, ratings, location, capacity, dates, and total price. Search by destination, dates, and guest count.
- **Explore details:** Open a listing to view its photo gallery, amenities, host information, reviews, and reservation panel.
- **Manage stays and trips:** The application includes authentication, booking flows, and hosting pages backed by a dedicated API.
- **Stay in sync:** The frontend uses shared application state and communicates with the backend through HTTP and Socket.IO.

## Frontend

The [frontend](https://github.com/noykatzav/staybnb-frontend) is a React application built with Vite. It turns the stay catalogue into a responsive browsing experience: guests can search by destination, dates, and party size, compare listings, inspect property galleries and reviews, and move into reservation and trip flows. Separate hosting pages support listing management.

React Router organizes the guest and host pages, while Redux manages shared stay, order, user, and interface state. A service layer keeps API calls separate from components and provides a local data mode for development. The interface is styled with CSS and reusable components.

## Backend

The [backend](https://github.com/noykatzav/staybnb-backend) is a Node.js and Express API backed by MongoDB. It handles stay search and pagination, listing records, user accounts, authentication, orders, and stay reviews. Its routes separate request handling from the services that access data, making the application easier to extend and maintain.

The server also supports Socket.IO connections and image uploads through Cloudinary. In production, it serves the built frontend alongside the API, giving visitors one address for the live application.

## Engineering challenge: responsive search header

**Challenge.** The search form needed to keep destination, dates, and guests easy to reach without taking up valuable space as visitors browsed listings. The desktop layout also did not fit the same interaction well on a phone.

**Approach.** I built a header that changes from an expanded search form to a compact sticky search bar on scroll and opens the selected field when visitors return to it. For mobile, I added a dedicated search dialog and bottom navigation. I extracted the transition behavior into a reusable hook and handled Escape, Tab navigation, focus return, and reduced-motion preferences.

**Result.** Visitors can continue searching from the listings or details pages on desktop and mobile, while the header leaves more room for the properties themselves. The work is documented in the [sticky header](https://github.com/noykatzav/staybnb-frontend/commit/d0164ec), [mobile search](https://github.com/noykatzav/staybnb-frontend/commit/d57be6c), and [animation refactor](https://github.com/noykatzav/staybnb-frontend/commit/b7f9cf0) commits.

## Technology

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite, React Router, Redux, CSS |
| Backend | Node.js, Express, MongoDB, Socket.IO |
| Media | Cloudinary image uploads |

The frontend and backend are maintained in separate repositories. This repository is the portfolio overview and contains the project presentation assets.

## Architecture

```mermaid
flowchart LR
    Browser[Visitor browser] --> React[React frontend]
    React -->|HTTP requests| Express[Express API]
    React <-->|Realtime events| Socket[Socket.IO server]
    Express --> MongoDB[(MongoDB)]
    Express -->|Image uploads| Cloudinary[Cloudinary]

    subgraph FrontendRepo[Frontend repository]
        React
    end

    subgraph BackendRepo[Backend repository]
        Express
        Socket
    end
```

The React application runs in the visitor's browser. The backend serves its API and Socket.IO connections, stores application data in MongoDB, and sends uploaded images to Cloudinary. In production, the Express server also serves the built frontend.

## How it works

### From search to results

1. The React search header writes destination, dates, guests, and other selections into the URL. `StayIndex` reads those values, applies default dates when needed, and converts a total-price selection into nightly bounds for the query.
2. The `loadStays` action calls `stayService`. Its entry point selects either a local browser-storage implementation or the remote HTTP implementation. In remote mode, the shared `httpService` sends the filters to `GET /api/stay`.
3. The Express controller validates the query, and the stay service turns it into MongoDB criteria. It returns a page of up to 20 stays with the total result count and page count. The frontend stores the latest response in Redux and uses the page information for the listings, map, and pagination controls.

### Representative API calls

| Request | Purpose |
| --- | --- |
| `GET /api/stay?destination=London&pageIdx=0&pageInfo=true` | Return matching stays and pagination information. |
| `GET /api/stay/price-range` | Calculate the minimum and maximum nightly prices for the current nonprice search filters. |
| `GET /api/stay/:id` | Load one property's details and reviews. |
| `POST /api/order` | Create a reservation for an authenticated guest. |
| `POST /api/upload` | Accept an image and return its Cloudinary URL and dimensions. |

The frontend's `socketService` connects to the backend's Socket.IO server for live events. Image uploads go through the frontend `uploadService` and the backend upload route before reaching Cloudinary; the browser does not need to upload directly to Cloudinary.

## Source code

- [Frontend repository](https://github.com/noykatzav/staybnb-frontend)
- [Backend repository](https://github.com/noykatzav/staybnb-backend)

## Try it

Open the [live application](https://staybnb-backend-t1tb.onrender.com/stay), browse the available homes, and select a listing to see its photos, details, reviews, and reservation options.
