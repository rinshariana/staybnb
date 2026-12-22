# Staybnb

Staybnb is a full-stack accommodation booking application. Guests can discover places to stay, compare listings, read reviews, and make reservations. A separate hosting area supports listing and reservation management.

- [Explore the live site →](https://staybnb-backend-t1tb.onrender.com/stay)
> Hosted on Render's free tier, which sleeps when idle — the first load can take up to a minute. After that it is quick.

  
- [Explore frontend →](https://github.com/noykatzav/staybnb-frontend)

- [Explore backend →](https://github.com/noykatzav/staybnb-backend)

## Highlights

- Search stays by destination, dates, guests, and property preferences; compare results in a list and on a map.
- Explore property photos, amenities, host details, reviews, and reservation options.
- Use guest booking flows and host management pages in a responsive interface.

## Demo

A short walkthrough of destination search, map results, a property gallery, and the reservation panel:

https://github.com/user-attachments/assets/d5495422-a097-4577-b973-5775c64238d8

### Search and map

![Staybnb search results for London with accommodation cards and an interactive map](assets/staybnb-map-search.png)

### Property details

![Staybnb property page showing the photo gallery and reservation panel](assets/staybnb-details.png)

## Technical overview

### Stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite, React Router, Redux, CSS |
| Backend | Node.js, Express, MongoDB, Socket.IO |
| Images | Cloudinary |

### Architecture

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

The [React frontend](https://github.com/noykatzav/staybnb-frontend) runs in the visitor's browser. React Router organizes guest and host pages, Redux manages shared state, and services keep data access separate from UI components. The stay service can use either local browser storage or the remote API during development.

The [Express backend](https://github.com/noykatzav/staybnb-backend) validates requests and handles stays, accounts, reviews, orders, and uploads. Its services query MongoDB and connect to Socket.IO and Cloudinary. In production, the server also serves the built frontend.

### Search request flow

1. The search header writes destination, dates, guests, and other selections into the URL. `StayIndex` reads them, applies default dates when needed, and converts total-price selections into nightly bounds.
2. `loadStays` calls `stayService`. In remote mode, `httpService` sends the filters to `GET /api/stay`.
3. The Express controller validates the query, and the stay service builds MongoDB criteria. It returns up to 20 stays plus the total and page count.
4. The frontend puts the latest response in Redux and uses the page information for the results list, map, and pagination.

### Key API calls

| Request | Purpose |
| --- | --- |
| `GET /api/stay?destination=London&pageIdx=0&pageInfo=true` | Return matching stays and pagination information. |
| `GET /api/stay/price-range` | Calculate nightly price bounds for the current nonprice filters. |
| `GET /api/stay/:id` | Load a property's details and reviews. |
| `POST /api/order` | Create a reservation for an authenticated guest. |
| `POST /api/upload` | Send an image through the backend to Cloudinary. |

The frontend's `socketService` connects to the backend Socket.IO server for live events. The frontend `uploadService` sends files to the backend upload route, which returns the Cloudinary image URL and dimensions.

---
## Engineering challenge: responsive search header

**Challenge.** The search form needed to keep destination, dates, and guests easy to reach without taking up valuable space as visitors browsed listings. The desktop layout also did not fit the same interaction well on a phone.

**Approach.** I built a header that changes from an expanded search form to a compact sticky search bar on scroll and opens the selected field when visitors return to it. For mobile, I added a dedicated search dialog and bottom navigation. I extracted the transition behavior into a reusable hook and handled Escape, Tab navigation, focus return, and reduced-motion preferences.

**Result.** Visitors can continue searching from the listings or details pages on desktop and mobile, while the header leaves more room for the properties themselves. See the [sticky header](https://github.com/noykatzav/staybnb-frontend/commit/d0164ec), [mobile search](https://github.com/noykatzav/staybnb-frontend/commit/d57be6c), and [animation refactor](https://github.com/noykatzav/staybnb-frontend/commit/b7f9cf0) commits.


> This repository is the portfolio overview. Application code lives in the linked frontend and backend repositories.

- [Explore frontend →](https://github.com/noykatzav/staybnb-frontend)

- [Explore backend →](https://github.com/noykatzav/staybnb-backend)

---

**[Explore the live Staybnb site →](https://staybnb-backend-t1tb.onrender.com/stay)**

> Hosted on Render's free tier, which sleeps when idle — the first load can take up to a minute. After that it is quick.
