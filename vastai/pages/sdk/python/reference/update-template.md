> Pinned source for Vast.ai main: [sdk/python/reference/update-template.mdx](https://github.com/vast-ai/docs/blob/27daefd93eb934382d022e85810a0e0d95c49531/sdk/python/reference/update-template.mdx)
> Canonical documentation: https://docs.vast.ai/sdk/python/reference/update-template

# VastAI.update_template

Update an existing template by creating a new version of it with a new hash\_id.

## Signature

```python
VastAI.update_template(
    hash_id: str,
    name: Optional[str] = None,
    image: Optional[str] = None,
    image_tag: Optional[str] = None,
    href: Optional[str] = None,
    repo: Optional[str] = None,
    login: Optional[str] = None,
    env: Optional[str] = None,
    ssh: bool = False,
    jupyter: bool = False,
    direct: bool = False,
    jupyter_dir: Optional[str] = None,
    jupyter_lab: bool = False,
    onstart_cmd: Optional[str] = None,
    search_params: Optional[str] = None,
    no_default: bool = False,
    disk_space: Optional[float] = None,
    readme: Optional[str] = None,
    hide_readme: bool = False,
    desc: Optional[str] = None,
    public: bool = False,
    runtype: Optional[str] = None,
    use_ssh: Optional[bool] = None,
    jup_direct: Optional[bool] = None,
    ssh_direct: Optional[bool] = None,
    use_jupyter_lab: Optional[bool] = None,
    docker_login_repo: Optional[str] = None,
    extra_filters: Optional[dict] = None,
    readme_visible: Optional[bool] = None,
    private: Optional[bool] = None,
    docker_login_user: Optional[str] = None,
    docker_login_pass: Optional[str] = None
) -> dict
```

## Parameters

**Property (type: str; required)**

**Property (type: Optional\[str])**

name of the template (required)

**Property (type: Optional\[str])**

docker container image to launch

**Property (type: Optional\[str])**

docker image tag (can also be appended to the end of the image name)

**Property (type: Optional\[str])**

link you want to provide

**Property (type: Optional\[str])**

link to repository

**Property (type: Optional\[str])**

registry credentials, as '-u USER -p PASSWORD \[REGISTRY]'. REGISTRY defaults to docker.io

**Property (type: Optional\[str])**

Contents of the 'Docker options' field

**Property (type: bool)**

Launch as an ssh instance type

**Property (type: bool)**

Launch as a jupyter instance instead of an ssh instance

**Property (type: bool)**

Use (faster) direct connections for jupyter & ssh

**Property (type: Optional\[str])**

For runtype 'jupyter', directory in instance to use to launch jupyter. Defaults to the image's working directory

**Property (type: bool)**

For runtype 'jupyter', Launch instance with jupyter lab

**Property (type: Optional\[str])**

contents of onstart script as single argument

**Property (type: Optional\[str])**

search offers filters

**Property (type: bool)**

Disable default search param query args

**Property (type: Optional\[float])**

disk storage space, in GB

**Property (type: Optional\[str])**

readme string

**Property (type: bool)**

hide the readme from users

**Property (type: Optional\[str])**

description string

**Property (type: bool)**

make template available to public

**Property (type: Optional\[str])**

API field, one of jupyter, ssh or args. Overrides `ssh` and `jupyter`.

**Property (type: Optional\[bool])**

API field, whether the instance gets SSH.

**Property (type: Optional\[bool])**

API field, whether Jupyter uses a direct connection.

**Property (type: Optional\[bool])**

API field, whether SSH uses a direct connection.

**Property (type: Optional\[bool])**

API field, launch JupyterLab rather than Jupyter Notebook.

**Property (type: Optional\[str])**

API field, the registry the credential belongs to.

**Property (type: Optional\[dict])**

API field, offer filters as a dict. Overrides `search_params`.

**Property (type: Optional\[bool])**

API field, whether the readme is shown. Inverse of `hide_readme`.

**Property (type: Optional\[bool])**

API field, whether the template is private. Inverse of `public`.

**Property (type: Optional\[str])**

API field, the registry username. Set it together with docker\_login\_pass, or pass `login` instead of all three.

**Property (type: Optional\[str])**

API field, the registry password or token.

## Returns

`dict`

## Example

```python
from vastai import VastAI

client = VastAI(api_key="YOUR_API_KEY")
result = client.update_template(
    hash_id="TEMPLATE_HASH_ID",
    name="pytorch-ssh",
    image="pytorch/pytorch",
    image_tag="2.4.0-cuda12.4-cudnn9-runtime",
    disk_space=32.0,
    ssh=True,
    direct=True,
)
print(result)
```
