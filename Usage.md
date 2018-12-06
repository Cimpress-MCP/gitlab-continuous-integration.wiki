# Usage

* [React Single Page Application example](#react-spa)

## react-spa

```yaml
# .gitlab-ci.yml

include: https://raw.githubusercontent.com/Cimpress-MCP/gitlab-continuous-integration/master/react-spa.gitlab-ci.yml

variables:
  BUCKET_SUFFIX: app.teamname

deploy-rev:
  variables:
    DOMAIN_NAME: int-app.teamname.company.com

deploy-int:
  variables:
    DOMAIN_NAME: int-app.teamname.company.com

deploy-prd:
  variables:
    DOMAIN_NAME: app.teamname.company.com
```