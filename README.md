# SGRE Solutions website

Static site served by GitHub Pages at https://sgresolutions.com (custom domain set in `CNAME`; do not edit it).

## Seller reviews

- Sellers submit reviews at https://sgresolutions.com/review.html. The form posts through FormSubmit to `sgresolutions1@gmail.com` with the subject **"New seller review - approve?"**.
- Nothing is published automatically. The "What Sellers Say" section on `index.html` (`#reviews`) renders only what is in `reviews.json`. It starts as `[]`, which shows the "Be the first to share your experience" message.

### How to approve a review

1. Open the emailed review. Check that the consent box says "Yes - OK to publish".
2. Copy it into `reviews.json` as a new object in the array, using the emailed first name and last initial, county/state, rating and text. Do not include the reviewer's email.

   ```json
   [
     {
       "name": "First L.",
       "location": "County, ST",
       "rating": 5,
       "text": "The review text, exactly as submitted (lightly edited for typos only).",
       "date": "Month YYYY"
     }
   ]
   ```

   Separate multiple reviews with commas. `rating` is 1 to 5, and `location` and `date` are optional.
3. Commit and push to `main`. GitHub Pages will publish it within a minute or two.

To reject a review, just don't add it. Keep `reviews.json` valid JSON (an empty list is `[]`).
