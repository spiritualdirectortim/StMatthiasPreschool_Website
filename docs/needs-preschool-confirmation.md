# St. Matthias Preschool website: items to confirm

Updated: 2026-12-08
Every fact on the new site comes from the live site (stmatthiaspreschool.org, captured 2026-11-05 into `docs/source-content/`) or the parish website. Nothing was invented. These items need a decision or a fact from the preschool before launch.

## A. Wording that speaks for a person or the school

1. **Director's name.** The faculty page says "Mrs. Rosemary Juarez-Gomez"; her letter and the parish site say "Rosemary Juarez". Since 2026-11-18 the new site follows the old site exactly: the letter is signed "Rosemary Juarez", the staff card and contact details say "Rosemary Juarez-Gomez". Confirm which she prefers.
2. **Body copy now matches the live site.** On 2026-11-18, at Rose's request, every section with a counterpart on stmatthiaspreschool.org was replaced with the live site's exact wording (director's letter, mission and philosophy, curriculum, each age group, toilet training, outdoor learning, every enrichment page, St. Charles, parent testimonials, communication, parent in-services, staff titles). Only obvious misspellings were fixed ("Spirtually", "experienc", "Old's", "social- emotional"). Headlines, short intro lines, homepage card blurbs, the tour steps, How to Enroll and the Admissions FAQ have no counterpart on the old site and were kept as written for the new site; Rose may want to review those.
3. **Mission statement.** The homepage band and `/about/#mission` now use the official 60-word statement word for word.
4. **"Is the preschool only for Catholic families?"** (Admissions FAQ). The answer leans on the director's "where all are welcome." Confirm the actual admissions policy.

## B. Facts the live site does not state (common parent questions)

5. **Ages and placement.** Preschool is shown as ages 3–4 (Ms. Jill's title) and pre-K as "the year before kindergarten." Confirm age cutoffs and birthday rules.
6. **Toilet training for ages 3+.** The toddler policy is clear. Are older children required to be toilet-trained?
7. **Enrichment schedule and cost.** How often are Music & Movement, Spanish and gardening? Are they included in tuition? Who leads toddler STEM (Bricks 4 Kidz or teachers)?
8. **School-year calendar.** On 2026-11-05 the live calendar had no events; on 2026-11-18 it listed 37 (Thanksgiving lunch and closures, the Dec. 2 Family Christmas Show, and more). The new site has no calendar yet and tells parents to ask on the tour. Decide whether to link a shared calendar (Google Calendar or the iCal feed) rather than copying dated events into the page.
9. **License number, ratios and class sizes.** Parents often look for a California Community Care Licensing number. Add it if the preschool wants it shown.
10. **Meals.** The site mentions a weekly snack menu only. Is lunch provided or packed?
11. **Teacher and staff emails.** The live site showed them without "@" and with inconsistent domains (for example "st.matthiasparish.org"). Only rosemary@ and smpsoffice@ are published.
12. **Parent socials.** The site says Preschool Advisory Board parent representatives "have helped host" them (from the Christmas social photo caption). Confirm.

## C. Photos and media

13. **Photo permission.** Every child photo came from the live site. Confirm signed photo releases cover the new site too. This includes the Christmas Parent Social collage now in Family Events (`/families/#events`), which shows parents and names three parent representatives (Madeline, Michelle and Mandy) in its caption.
14. **Photos still needed:** a high-resolution wide shot of the playground (hero quality), a Spanish lesson (the Spanish section, `/enrichment/#spanish`, uses the circle-time photo as a stand-in until one exists), Lisa Bamford's headshot at higher resolution (current file is 150 px), new headshots for Norma Guerrero, Jill Anderson and Jisela Moreno (the originals are cropped tight, with the top of the head at or past the edge), and a current preschool exterior.
15. **Testimonials.** The only testimonials are three YouTube videos (Angela, Nina, Alex). Short written quotes, with permission, would let the homepage show a parent's words without a click.
16. **Newsletters.** The two samples are from June and July 2024. Replace with a recent issue.
17. **Social media.** The live site's Facebook, X, Instagram and Flocknote icons pointed to placeholder pages, so they were dropped. Send real account links if they exist.

## D. Launch

18. **Domain and redirects.** `vercel.json` redirects all 31 old eCatholic page URLs to their new homes, so bookmarks and search results keep working once stmatthiaspreschool.org points here. Link previews (the picture shown when a page is shared by text, email or social media) use full `https://stmatthiaspreschool.org/images/share/…` addresses, so they appear only after the domain points to the new site. If the site launches on a different address (including `www.`), change `seo.siteUrl` in `data/site.json`, run the build, and change the canonical and `og:` lines in all seven pages.
19. **Tuition** is shown as "updated July 6, 2026." Update `admissions/index.html` and the FAQ together when rates change.
20. **Google Business Profile and Search Console.** After launch, someone with the preschool's Google account should claim or update the Google Business Profile (name, address, phone and hours matching the site) and submit the sitemap in Google Search Console. See `docs/site-architecture.md`, section 8.
21. **Map position.** The structured data places the preschool at 37.4741, -122.2605 (533 Canyon Road, from OpenStreetMap). Confirm the pin sits on the preschool.
