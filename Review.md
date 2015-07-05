A review is a {whatHappened, hopes, features, regrets} tuple.  In JSON, it has the general form:

```JSON
reviews: {
  "facebook.com": {
    whatHappened: {},
    hopes: {},
    features: {},
    regrets: {}
  }
}
```


* whatHappened is a [[timeline]] object describing an observed set of engagements (for instance, an app download followed by bouts of use)

```JSON
    whatHappened: {
      url: 'facebook.com',
      name: 'facebook.com'
      window: [1430438400, 1436099325],
      tracks: {
        usage: {
          bouts: {
            0: [1430438400, 1430439400],
            1: [1430448400, 1430449400]
          }
        }
      }
    },
```


* hopes describes the set of outcomes which the user had in mind might be achieved through the engagements and whether or not they occurred.  for instance, getting fit maybe be a hope for running

```JSON
    hopes: {
      'potluck-dinners': {
        window: [1430438400, 1436099325],
        tracks: {
          usage: { regular: { seconds: 7200, every: 604800 } },
          payoffs: { occurrences: { count: 1, 0: 12093801283 } },
          abandonments: { occurrences: { count: 1, 0: 12093801283 } }
        }
      },
      'a-lover': {
        window: [1430438400, 1436099325],
        tracks: {
          usage: { regular: { seconds: 7200, every: 604800 } },
          payoffs: { occurrences: { count: 1, 0: 12093801283 } },
          abandonments: { occurrences: { count: 1, 0: 12093801283 } }
        }
      }
    },
```


* features capture the benefits of the engagement which are not payoffs but are inherent to the engagement itself, for instance exercise is a feature of running

```JSON
    features: {
      'connecting-with-friends': {
        actual: {
          window: [1430438400, 1436099325],
          tracks: {
            usage: { regular: { seconds: 7200, every: 604800 } }
          }
        },
        ideal: {
          window: [1436099325],
          tracks: {
            usage: { regular: { seconds: 7200, every: 604800 } }
          }
        }
      }
    },
```


* regrets are features which were *missing* from the engagement, and which are sufficient to make you wish you hadn't engaged

```JSON
    regrets: {
      'vitality': {
        actual: {
          window: [1430438400, 1436099325],
          tracks: {
            usage: { regular: { seconds: 7200, every: 604800 } }
          }
        },
        ideal: {
          window: [1436099325],
          tracks: {
            usage: { regular: { seconds: 7200, every: 604800 } }
          }
        }
        trumpedBy: '..'
      }
    }
```


The IDs of hopes, features, and regrets refer to a common dictionary of HumanConcerns.
