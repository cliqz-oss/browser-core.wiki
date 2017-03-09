https://github.com/cliqz-oss/browser-core/tags
Steps to reproduce the build:

npm install
./fern.js install
./fern.js build configs/amo.json --no-maps --freshtab --environment=production
cd build
fab package:beta=False,channel=amo