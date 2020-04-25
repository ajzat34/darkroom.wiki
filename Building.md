### If you would like to build Darkroom yourself:
1. Clone the repo: `git clone https://github.com/ajzat34/darkroom.git`
1. Enter the directory: `cd darkroom`
1. Install dependencies: `npm install`
1. You may need to run `./node_modules/.bin/electron-rebuild` to fix non-electron modules
1. Make sure it works: `npm start`
1. Make it: `npm run make`
1. Check `out/make/...` or `out/darkroom...` for the result.
   1. `out/make/...` will usually have a packaged installer, or zip. 
   1. `out/darkroom...` will usually have a .app or .exe.