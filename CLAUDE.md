# Never delete leads

Owner rule, 28 December 2026. Never delete a lead or lead match on findroofingpros.com, by API, script or admin screen,
including test and spam ones. Mark them instead: status 6 (closed) or 7 (spam) with a note saying why.
The BD helper `h10/apply_partd.py` `api()` refuses such deletes. Do not work around it. Keep homeowner details out of logs and repos.
