# UI/UX and State Management

## Design Principles
- **Material UI**: Used for a clean and responsive user interface.
- **Custom Styling**: Custom components styled to enhance user experience.

## State Management >``(Redux)``
- **Global State**: Redux is used to manage app-wide states such as user authentication, course data, and assignment statuses.
- **Action/Reducer Pattern**: Follows the Redux pattern of actions, reducers, and the store.
- Example:
  - **Actions**: `LOGIN`, `LOGOUT`, `FETCH_COURSES`
  - **Reducers**: Handle state updates.

## API Communication
- **Axios**: Used to fetch and submit data to the backend API (e.g., user login, course fetching).
- **API Endpoints**:
  - `POST /login`
  - `GET /courses`
  - `POST /submit-assignment`
