### [Solved] Issue "Face Enhancer Not Found"

**Try the following:**

1. Uninstall the current version of basicsr:\
`pip uninstall basicsr -y`

2. install basicsr directly from its GitHub repository:\
`pip install git+https://github.com/xinntao/BasicSR.git@master`

1. After installation is complete, also reinstall gfpgan:\
`pip uninstall gfpgan -y`\
`pip install git+https://github.com/TencentARC/GFPGAN.git@master`

**Source:**
https://github.com/hacksider/Deep-Live-Cam/issues/266#issuecomment-2287891345