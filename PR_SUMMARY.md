# Bug Fixes

## Problem
The job status API was returning broken links and failing to properly handle job lookups. Users were getting 404 errors when trying to check job status because the URLs were missing the `/job/` path segment, and the status endpoint wasn't receiving the required `base_url` parameter needed to construct proper response links.

## Changes Made

### Fixed job.py return value
- Updated return statement in `deploy/docker/job.py` to pass `base_url` parameter to `handle_task_status`
- This ensures proper URL construction for status responses

### Fixed API URL handling  
- Fixed missing `/job/` path segment in API response links in `deploy/docker/api.py`
- Updated `_links` URLs from `/llm/{task_id}` to `/llm/job/{task_id}`
- Fixed both self and status/refresh link generation

## Files Changed
- `deploy/docker/job.py` - 1 line changed
- `deploy/docker/api.py` - 4 lines changed

## Commits
- `8e8a940` - First bugfix, updated return
- `1a3761c` - bug fix for slashes, as well as not finding the job at the current url.