# Dummy Data Rules

- Display dummy data only when the application is running in development mode and being accessed through `localhost`. Both conditions must be true.
- In deployed environments, keep dummy data disabled. If real data is empty or fails to load, show the appropriate empty or error state instead of falling back to dummy data.
