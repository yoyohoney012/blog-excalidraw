## Task 2: Install Jekyll and dependencies for the Excalidraw blog - Summary

### What I did
1. Verified Jekyll was not installed (`command -v jekyll` failed)
2. Created Gemfile with Jekyll 4.3 and Jekyll-feed 0.15 dependencies
3. Installed Ruby and Bundler (needed for bundle install)
4. Ran `bundle install` to install Jekyll and dependencies
5. Verified Jekyll command is now available
6. Added Gemfile and Gemfile.lock to git and committed

### What I found/accomplished
- Jekyll 4.4.1 and Jekyll-feed 0.17.0 were successfully installed along with 34 dependency gems
- The Jekyll executable is now available at `/data/data/com.termux/files/usr/bin/jekyll`
- Created `Gemfile` and `Gemfile.lock` in the blog-excalidraw directory
- Made git commit `fcb3563` with message "Add Jekyll dependencies"

### Files created/modified
- Created: `Gemfile`
- Created: `Gemfile.lock`
- Modified: git repository (added files and committed)

### Issues encountered
- Bundler was not initially installed - had to install Ruby first via pkg, then gem install bundler
- Initial bundle install attempts failed due to network connection resets - succeeded on retry with longer timeout
- Required installing Ruby package since it wasn't available in the initial environment