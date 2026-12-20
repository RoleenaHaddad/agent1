## First Card Template Comparison

Unlike `USER_PROMPT` in `article.py` (which hardcoded a single event), `USER_PROMPT_TEMPLATE` uses a `{candidate_profile}` placeholder that `profile.py` fills dynamically at runtime. That separation lets the same script process any number of candidates consistently without rewriting the prompt for each CV.
