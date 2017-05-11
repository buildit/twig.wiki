# Step 1 - getting twig ready to accept your data

Create a Model and a Twiglet on your twig server of choice (this example is going to use http://staging.twig2.riglet)

# Step 2 - establishing some api variables.

    const rp = require('request-promise-native');

    const api = process.env.TWIG_API_URL;
    const email = process.env.TWIG_API_EMAIL;
    const password = process.env.TWIG_API_PASSWORD;
    const twigletName = escape('twiglet for event api demo');


# Step 3 - logging in to the API.

The API uses a cookie-based authentication so all requests must send that cookie. Authentication is as simple as sending a login request, receiving a cookie back and then returning that cookie with each subsequent modification request.

    /**
     * Login and keep the cookie.
     *
     * @returns RequestPromise.
     */
    function login() {
      const options = {
        body: {
          email,
          password,
        },
        jar: true, // this keeps the cookie in request-promise
        json: true,
        method: 'POST',
        uri: `${api}/login`,
      };
      return rp(options);
    }

# Step 4 - creating a patch route

There are plenty of ways to get data to your twiglet, I am choosing to do a patch route because I am only changing nodes and links but I want the name and description to stay the same. API documentation is available at {your api uri}/documentation. In this example, that would be located at: http://staging.twig-api.riglet/documentation.

Twig uses couchdb as its data store which means that we have to get the _rev key from the server before we can do any posting (ensures that you have the most updated version of the twiglet before modifications.) We are going to start by getting our twiglet so that we can patch with the correct _rev key. Every modification must come with a commit message for ease of tracking.

    /**
     * Updates the nodes and links on a Twiglet.
     *
     * @param {string} commitMessage the commit message for this update (recorded with your name)
     * @param {Array} links an array of links, see API documentation for latest requirements.
     * @param {Array} nodes an array of nodes, see API documentation for latest requirements.
     * @returns RequestPromise.
     */
    function patchTwiglet(commitMessage, links, nodes) {
      const getOptions = {
        method: 'GET',
        transform(body) {
          return JSON.parse(body);
        },
        uri: `${api}/twiglets/${twigletName}`,
      };
      return rp(getOptions).then(({ _rev }) => {
        const patchOptions = {
          body: {
            _rev,
            commitMessage,
            links,
            nodes,
          },
          jar: true, // this sends any cookies up with the request.
          json: true,
          method: 'PATCH',
          uri: `${api}/twiglets/${twigletName}`,
        };
        return rp(patchOptions);
      });
    }

# Step 5 - Marking an event

Events are not automatically created on Twiglets when a modification is made (think of this as the difference between a commit and a push). In order to mark an event we must make another request to the API, currently this only requires us to name the event but check API documentation for latest requirements.

    /**
     * Creates an event on the Twiglet.
     *
     * @param {any} name what the event should be called.
     * @returns RequestPromise
     */
    function createEvent(name) {
      const postOptions = {
        body: {
          name,
        },
        jar: true, // this sends any cookies up with the request.
        json: true,
        method: 'POST',
        uri: `${api}/twiglets/${twigletName}/events`,
      };
      return rp(postOptions);
    }

# Step 6 - getting some nodes and links.

More than likely your nodes and links are going to be dynamically generated but for this example we are just going to pretend that is happening

    /**
     * Random function to get some nodes and links
     *
     * @returns Object { links: Array<Link>, nodes: Array<Node> }
     */
    function getNodesAndLinks() {
      return {
        links: [
          {
            attrs: [{ key: 'rebel', value: 'alliance' }],
            id: 'l1',
            source: 'n1',
            target: 'n5',
          },
          { id: 'l2', source: 'n2', target: 'n3' },
          { id: 'l3', source: 'n3', target: 'n2' },
          { id: 'l4', source: 'n4', target: 'n2' },
          { id: 'l5', source: 'n2', target: 'n1' },
        ],
        nodes: [
          {
            attrs: [{ key: 'email', value: 'ben.hernandez@wipro.com' }],
            id: 'n1',
            name: 'Ben Hernandez',
            type: 'entity1',
          },
          { id: 'n2', name: 'Someone Else', type: 'entity2' },
          { id: 'n3', name: 'Another Name', type: 'entity3' },
          { id: 'n4', name: 'Random Person', type: 'entity4' },
          { id: 'n5', name: 'Outta Names', type: 'entity1' },
        ],
      };
    }

# Step 7 - our initial push to our twiglet

Now that we have some nodes and links and the ability to push them up to our Twiglet, let's go ahead and create an initial state.  Since all of our functions are already setup for us, this should be really easy.

    /**
     * Uploads the basic nodes and links to our twiglet.
     *
     * @returns RequestPromise
     */
    function firstCommitAndEvent() {
      const { links, nodes } = getNodesAndLinks();
      return login()
      .then(() => patchTwiglet('initial commit', links, nodes))
      .then(() => createEvent('Twiglet Start'))
      .then(() => console.log('success! first commit and event pushed')); // eslint-disable-line no-console
    }

# Step 8 - Updating a Twiglet and creating a new event.

There are not going to be a lot of differences between this one and the one before it but let's say that this was a map of people and someone (Ben) got fired for his terrible wiki writing skills.  Let's model that below.

    /**
     * Uploads a new set of nodes and links that reflect Ben being fired.
     *
     * @returns RequestPromise
     */
    function secondCommitAndEvent() {
      const { links, nodes } = getNodesAndLinks();
      // first remove all of the links to Ben and replace them with Outta Names.
      const newLinks = links.map((link) => {
        const newLink = Object.assign({}, link);
        newLink.source = newLink.source === 'n1' ? 'n5' : newLink.source;
        newLink.target = newLink.target === 'n1' ? 'n5' : newLink.target;
        return newLink;
      }).filter(link => link.source !== link.target);

      // change Ben's node to be Red and bigger than normal, add dismissed status to his attributes.
      const newNodes = nodes.map((node) => {
        if (node.name !== 'Ben Hernandez') {
          return node;
        }
        const firedNode = Object.assign({}, node);
        firedNode._color = '#ff0000';
        firedNode._size = 100;
        const newAttrsArray = firedNode.attrs.map(n => n);
        newAttrsArray.push({ key: 'status', value: 'dismissed' });
        firedNode.attrs = newAttrsArray;
        return firedNode;
      });
      return login()
      .then(() => patchTwiglet('initial commit', newLinks, newNodes))
      .then(() => createEvent('Ben was fired'))
      .then(() => console.log('success! second commit and event pushed')); // eslint-disable-line no-console
    }

# Step 9 - pushing all of this to our Twiglet.

    firstCommitAndEvent()
    .then(() => secondCommitAndEvent())
    .catch(error => console.error(' (╯°□°）╯︵ ┻━┻) ', error)); // eslint-disable-line no-console

# Step 10 - profit, run your program,

    TWIG_API_URL=http://staging.twig-api.riglet/v2 TWIG_API_EMAIL=ben.hernandez@corp.riglet.io TWIG_API_PASSWORD=********** node index.js

# Entire program

The entire program is reproduced below so you can just copy and paste if you want instead of putting it together piecemeal from the above.

    const rp = require('request-promise-native');

    const api = process.env.TWIG_API_URL;
    const email = process.env.TWIG_API_EMAIL;
    const password = process.env.TWIG_API_PASSWORD;
    const twigletName = escape('twiglet for event api demo');

        /**
         * Login and keep the cookie.
         *
         * @returns RequestPromise.
         */
        function login() {
          const options = {
            body: {
              email,
              password,
            },
            jar: true, // this keeps the cookie in request-promise
            json: true,
            method: 'POST',
            uri: `${api}/login`,
          };
          return rp(options);
        }


    /**
     * Updates the nodes and links on a Twiglet.
     *
     * @param {string} commitMessage the commit message for this update (recorded with your name)
     * @param {Array} links an array of links, see API documentation for latest requirements.
     * @param {Array} nodes an array of nodes, see API documentation for latest requirements.
     * @returns RequestPromise.
     */
    function patchTwiglet(commitMessage, links, nodes) {
      const getOptions = {
        method: 'GET',
        transform(body) {
          return JSON.parse(body);
        },
        uri: `${api}/twiglets/${twigletName}`,
      };
      return rp(getOptions).then(({ _rev }) => {
        const patchOptions = {
          body: {
            _rev,
            commitMessage,
            links,
            nodes,
          },
          jar: true, // this sends any cookies up with the request.
          json: true,
          method: 'PATCH',
          uri: `${api}/twiglets/${twigletName}`,
        };
        return rp(patchOptions);
      });
    }

    /**
     * Creates an event on the Twiglet.
     *
     * @param {any} name what the event should be called.
     * @returns RequestPromise
     */
    function createEvent(name) {
      const postOptions = {
        body: {
          name,
        },
        jar: true, // this sends any cookies up with the request.
        json: true,
        method: 'POST',
        uri: `${api}/twiglets/${twigletName}/events`,
      };
      return rp(postOptions);
    }

    /**
     * Random function to get some nodes and links
     *
     * @returns Object { links: Array<Link>, nodes: Array<Node> }
     */
    function getNodesAndLinks() {
      return {
        links: [
          {
            attrs: [{ key: 'rebel', value: 'alliance' }],
            id: 'l1',
            source: 'n1',
            target: 'n5',
          },
          { id: 'l2', source: 'n2', target: 'n3' },
          { id: 'l3', source: 'n3', target: 'n2' },
          { id: 'l4', source: 'n4', target: 'n2' },
          { id: 'l5', source: 'n2', target: 'n1' },
        ],
        nodes: [
          {
            attrs: [{ key: 'email', value: 'ben.hernandez@wipro.com' }],
            id: 'n1',
            name: 'Ben Hernandez',
            type: 'entity1',
          },
          { id: 'n2', name: 'Someone Else', type: 'entity2' },
          { id: 'n3', name: 'Another Name', type: 'entity3' },
          { id: 'n4', name: 'Random Person', type: 'entity4' },
          { id: 'n5', name: 'Outta Names', type: 'entity1' },
        ],
      };
    }

        /**
         * Uploads the basic nodes and links to our twiglet.
         *
         * @returns RequestPromise
         */
        function firstCommitAndEvent() {
          const { links, nodes } = getNodesAndLinks();
          return login()
          .then(() => patchTwiglet('initial commit', links, nodes))
          .then(() => createEvent('Twiglet Start'))
          .then(() => console.log('success! first commit and event pushed')); // eslint-disable-line no-console
        }

    /**
     * Uploads a new set of nodes and links that reflect Ben being fired.
     *
     * @returns RequestPromise
     */
    function secondCommitAndEvent() {
      const { links, nodes } = getNodesAndLinks();
      // first remove all of the links to Ben and replace them with Outta Names.
      const newLinks = links.map((link) => {
        const newLink = Object.assign({}, link);
        newLink.source = newLink.source === 'n1' ? 'n5' : newLink.source;
        newLink.target = newLink.target === 'n1' ? 'n5' : newLink.target;
        return newLink;
      }).filter(link => link.source !== link.target);

      // change Ben's node to be Red and bigger than normal, add dismissed status to his attributes.
      const newNodes = nodes.map((node) => {
        if (node.name !== 'Ben Hernandez') {
          return node;
        }
        const firedNode = Object.assign({}, node);
        firedNode._color = '#ff0000';
        firedNode._size = 100;
        const newAttrsArray = firedNode.attrs.map(n => n);
        newAttrsArray.push({ key: 'status', value: 'dismissed' });
        firedNode.attrs = newAttrsArray;
        return firedNode;
      });
      return login()
      .then(() => patchTwiglet('initial commit', newLinks, newNodes))
      .then(() => createEvent('Ben was fired'))
      .then(() => console.log('success! second commit and event pushed')); // eslint-disable-line no-console
    }

    firstCommitAndEvent()
    .then(() => secondCommitAndEvent())
    .catch(error => console.error(' (╯°□°）╯︵ ┻━┻) ', error)); // eslint-disable-line no-console



