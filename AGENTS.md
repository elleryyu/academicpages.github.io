## Cursor Cloud specific instructions

This is a **Jekyll-based static site** (academicpages template). There is no database, no backend API, and no automated test suite.

### Services

| Service | Command | Notes |
|---|---|---|
| Jekyll dev server | `bundle exec jekyll serve --config _config.yml,_config.dev.yml --host 0.0.0.0 --port 4000` | Serves at `localhost:4000` with live reload. The `_config.dev.yml` override sets the URL to localhost and disables analytics. |
| JS build | `npm run build:js` | Minifies JS assets into `assets/js/main.min.js`. Only needed after editing JS source files. |

### Key caveats

- **No Gemfile.lock**: This repo has no committed `Gemfile.lock`. Running `bundle install` resolves and locks dependencies fresh each time. The README advises deleting `Gemfile.lock` if you see security vulnerability notices.
- **Bundle path**: Gems are installed to `vendor/bundle` (configured via `.bundle/config`) to avoid needing root permissions. The update script handles this.
- **GitHub Metadata warning**: You will see `GitHub Metadata: No GitHub API authentication could be found` during builds. This is expected and harmless in local development; it just means some GitHub-specific metadata fields may be missing.
- **No linter/test suite**: This project has no configured linter (e.g., no ESLint, RuboCop, or htmlproofer). The closest verification is `bundle exec jekyll build` (site builds without errors) and `npm run build:js` (JS minification succeeds).
- **Python markdown generators**: The `markdown_generator/` directory has Python/Jupyter scripts for generating publication/talk markdown from TSV files. These are optional helper tools, not part of the core site build.
- **Config reload**: Changes to `_config.yml` or `_config.dev.yml` require restarting the Jekyll server; they are not picked up by live reload.
