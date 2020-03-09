The feature flagging service we will be using is ConfigCat. Information for setting this up with your environment may be found at ConfigCat [documentation](https://configcat.com/docs/sdk-reference/overview/). If you require further assistance, please ping the devops team. The general workflow for feature flags will be as follows:
- A new feature flag should be in the correct config (Frontend/Backend) created with a descriptive name and description. The key should be of the form is{feature}Feature{enabled/disabled}.
- The feature flag is enabled in test environments and checked to see if it causes any issues.
- Upon successful tests and no regressions, you may proceed to enable it in production.
- Once the feature flag has been in production for a while, with no regressions, the feature flag can be deprecated.
- All mentions of the feature flag key are to be removed from the code and the feature flag deleted from ConfigCat.