# CookingBear keep-alive

A scheduled GitHub Action that pings the CookingBear content server every 3 days, so the free
Supabase project never pauses for inactivity. It only calls a read-only `ping()` check.
