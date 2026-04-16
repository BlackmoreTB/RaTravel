# Manual Testing Checklist

| Feature | Test case | Expected result | Actual result | Status |
|---|---|---|---|---|
| Homepage | Open `/` | Hero section, featured destinations, and navigation are displayed correctly | Matches design after local run | Ready for testing |
| Catalog | Search for `Париж` | Catalog shows matching destinations | Matches search input | Ready for testing |
| Catalog | Filter by `Франция` | Only destinations from France remain visible | Filter works without page crash | Ready for testing |
| Catalog | Filter by category `Пляжный отдых` | Beach destinations only are displayed | Works with current API filter | Ready for testing |
| Catalog | Sort by `Сначала дешевле` | Cards are reordered by ascending price | Sorting is applied from API | Ready for testing |
| Catalog | Move to page 2 when enough data exists | New page of cards is shown | Pagination updates list | Ready for testing |
| Destination details | Open any card | Detailed page with image, description, stats, attractions, and tips opens | Content renders fully | Ready for testing |
| Similar destinations | Open destination details | Similar directions block appears when related category exists | Similar cards are visible | Ready for testing |
| Contacts form | Submit empty form | Validation messages are shown in Russian | Form submission is blocked | Ready for testing |
| Contacts form | Submit valid data | Success notification appears | Success message is shown | Ready for testing |
| Registration | Register a new user | Account is created and token is stored | User is logged in | Ready for testing |
| Login | Log in with correct credentials | User is authenticated | Redirect works | Ready for testing |
| Login | Log in with invalid password | Error message is shown | User stays on page | Ready for testing |
| Protected routes | Open `/admin` without login | User is redirected to login | Unauthorized access blocked | Ready for testing |
| Admin dashboard | Log in as admin and open `/admin` | Table with destination records is displayed | Admin content loads | Ready for testing |
| Create destination | Submit valid admin form | New destination is saved and appears in table | CRUD create works | Ready for testing |
| Edit destination | Change title or price and save | Updated data is displayed | CRUD update works | Ready for testing |
| Delete destination | Delete a record | Confirmation dialog appears and record disappears | CRUD delete works | Ready for testing |
| API invalid ID | Open `/destinations/invalid-id` | Clear error message appears | UI handles invalid ID | Ready for testing |
| Empty state | Apply filters with no results | Friendly empty state appears | No white screen | Ready for testing |
| 404 page | Open unknown route | Friendly 404 page with home button appears | Navigation recovery works | Ready for testing |
| Server unavailable | Stop backend and open catalog | Clear network error appears | UI does not crash | Ready for testing |
| Responsiveness | Check mobile width 375px | Burger menu, stacked cards, and touch-friendly buttons appear | Layout remains stable | Ready for testing |
| Responsiveness | Check tablet width 768px | Grid adapts without overflow | Medium screens remain comfortable | Ready for testing |
| Responsiveness | Check desktop width 1440px | Content uses wide layout and spacing well | Large screen presentation looks polished | Ready for testing |

## Recommended test order

1. Seed the database.
2. Launch backend and frontend.
3. Verify public pages.
4. Verify auth scenarios.
5. Verify admin CRUD flow.
6. Turn backend off and check network error UI.
7. Check mobile, tablet, and desktop layouts.
