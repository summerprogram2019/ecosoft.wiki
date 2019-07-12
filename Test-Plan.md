# Functional Tests
## Step Tracking
A key part of the app is step tracking. As the user walks around with the app running, their steps should be accurately tracked and displayed. Users should not be able to get steps easily by doing nothing, or through cheating methods such as shaking their phone.

|||
|-|-|
| **Sequence of Events** | Walking around properly registers steps |
| **Success Criteria** | Step counter increases as the user moves around |
| **Pre-Requisites** | User is logged in, app is running |
| **Known Issues** | Step tracking may be too sensitive |

**Steps**
1. Check current number of steps
2. Walk around, carrying phone in pocket
3. Check that the number of steps has increased


|||
|-|-|
| **Sequence of Events** | Keeping phone still does not increment steps |
| **Success Criteria** | Step counter does not change |
| **Pre-Requisites** | User is logged in, app is running |
| **Known Issues** | Step tracking may be too sensitive |

**Steps**
1. Place phone in a stable location and do not move it
2. Check current number of steps
3. Wait several minutes
4. Ensure that the number of steps has not changed

## Other Tests
### Unit Testing
For some backend classes, unit tests are written to ensure that developer changes do not break existing features.

|||
|-|-|
| **Sequence of Events** | Unit Tests are executed after developers make code changes. |
| **Success Criteria** | All unit tests pass |
| **Known Issues** | Unit test coverage can be improved substantially |

### Continuous Integration
For continuous integration, TravisCI is used to ensure that the build is stable independent of machine. This allows for greater reassurance, especially when making merge requests between branches.
![Travis CI Example](https://github.com/summerprogram2019/ecosoft/blob/develop/wiki/img/thumbnail_image.png)

|||
|-|-|
| **Sequence of Events** | TravisCI automatically attempts a build when a merge request is made |
| **Success Criteria** | TravisCI builds successfully |
| **Known Issues** | Long set up and running time, integration doesn't run as well as expected|