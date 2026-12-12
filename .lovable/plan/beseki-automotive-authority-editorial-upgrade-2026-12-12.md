# BESEKI Automotive Authority & Editorial Upgrade

## Stages
1. **People and publishing:** Create a factual `/team/john-mulama` profile using John’s existing author record, CMS-managed team directory, and clearer author/contact links. Simplify the existing studio/editor workflow while preserving existing login, review, publish permissions, records, and article URLs.
2. **Content and browsing:** Add Automotive, Technology, Digital Marketing, and Leadership categories to the existing editorial system; improve category discovery, related reading, featured content, and links between relevant guidance, vehicles, services, and contact.
3. **Business pages:** Refresh the homepage and About page with BESEKI’s automotive-plus-technology positioning, mission, vision, approach, and real team records; remove unsupported biographies.
4. **Search readiness and quality checks:** Strengthen article/person/organization/breadcrumb structured data, canonical and social metadata, sitemap/robots behavior, then test existing and new article URLs, publishing access, and desktop/mobile layouts. Add distinct useful Kenya-focused car articles without replacing or duplicating existing posts.

## Technical details
- Reuse the current TanStack Start routes, Supabase-backed `authors`, `categories`, and `posts`, and existing authenticated studio. No new tables or breaking route changes are planned.
- Keep John’s profile factual: Head of IT, Software and Digital Marketing. Do not invent credentials, results, experience, or social accounts; add LinkedIn/GitHub only after their public URLs are confirmed.
- Add category records to the current category table and create new editorial content through the existing content model; no schema migration is expected.
- Use existing BESEKI design tokens and point dealership calls to `https://beseki.com`.
