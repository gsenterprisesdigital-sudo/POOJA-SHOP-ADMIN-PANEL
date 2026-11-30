# GS Enterprises – Catalogue Admin V2

Upload index.html, config.js and admin.js to the root of the separate gs-pooja-admin GitHub repository. Enable GitHub Pages on main/root. Uses the supplied existing Supabase project and public publishable key. Never place a service-role key in these files.

Prerequisites: run GS-Pooja-Master-V2.sql once on a fresh puja_ installation and authorize the existing user via the puja_admins insert from the setup instructions. The admin uses the default Supabase Auth storage key, matching the supplied existing CRM. Open the CRM and authenticate on the SAME origin (scheme + hostname + port); then open this admin in the same browser/profile. Different paths on the same github.io hostname share storage. Different domains or browsers do not. No login form or anonymous write policy is included. If no valid session or permission is available, editing is blocked.

Features: dashboard, products, multiple images (public bucket), pricing, catalogues, banners, customers, brands, categories, orders and settings. Product pictures are owner uploads; none invented. Existing order records can be edited; public checkout is not yet built. No live database connection or browser integration test was performed. JS syntax checked. Existing CRM files and data are unchanged. Bulk Excel import, PWA, and advanced analytics are not included in this build.
