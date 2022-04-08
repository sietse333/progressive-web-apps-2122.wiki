## What is a service worker

A service worker is a type of web worker. It's essentially a JavaScript file that runs separately from the main browser thread, intercepting network requests, caching or retrieving resources from the cache, and delivering push messages.

Service workers enable applications to control network requests, cache those requests to improve performance, and provide offline access to cached content. Caching resources will make content load faster under most network conditions.

A service worker goes through three steps in its lifecycle:
- Registration
- Installation
- Activation

To install a service worker, you need to register it in your main JavaScript code. Registration tells the browser where your service worker is located, and to start installing it in the background.

Once the the browser registers a service worker, installation can be attempted. This occurs if the service worker is considered to be new by the browser, either because the site currently doesn't have a registered service worker, or because there is a byte difference between the new service worker and the previously installed one.

A service worker installation triggers an install event in the installing service worker. We can include an install event listener in the service worker to perform some task when the service worker installs.

Once a service worker has successfully installed, it transitions into the activation stage. If there are any open pages controlled by the previous service worker, the new service worker enters a waiting state. The new service worker only activates when there are no longer any pages loaded that are still using the old service worker. This ensures that only one version of the service worker is running at any given time.

## Client side vs server side rendering




## Speed wafs

This is the speed of my original wafs project
![og wafs](https://user-images.githubusercontent.com/43068118/161925566-201151ac-ff80-47b6-825e-c78536127992.png)


## Speed progressive wafs

After some improvements i learned in the lessons i got it down to 99. But i just scaled the images down to a few pixels so it was kind of cheating. I also had some orange stats left that i wanted to take care of
![snelheid voorbeeld](https://user-images.githubusercontent.com/43068118/161925688-66c0fb0b-025f-440c-a6d2-cbde44a0156f.png)


## Final speed progressive wafs

Finally i got it down to a 100 consistently. I only miss the 100 for best practices because i dont scale the images dynamically. But i didnt get that to work in time sadly.
![final desktop](https://user-images.githubusercontent.com/43068118/161926051-c22442a8-c7a2-414a-b32d-80143d487d2b.png)


