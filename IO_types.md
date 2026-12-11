
# Input and Output types
The input/output (IO) type of Apps determine the connectivity within a Workflow. The Apps on MoveApps are based on different programming languages (currently R and Python), and each App uses functions that require a specific data input type and provide a specific data output type. Thus, each App is characterised by those two input/output types. The input and output does not have to be of the same type. Apps can only be added in sequence into a Workflow if the output type of the previous App matches the input type of the next App. Some IO types can be translated into each other using Translator Apps enabling to connect Apps with different IO types within one Workflow. These translator Apps will be [added automatically](translator.md) when an App is added to the Workflow. 

When submitting an App to MoveApps, the runtime environment (R or Python) needs to be indicated, as well as the input and output types of your App. Note that the IO types and runtime environment will be fixed to the App and cannot be changed afterwards.

The following IO types are currently available in MoveApps

## IO types for R
- [move2::move2_loc](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/move2_move2_loc/README.md ':ignore')
- [move2::move2_nonloc](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/move2_move2_nonloc/README.md ':ignore')
- [ctmm-telemetry-list](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/ctmm_telemetry_list/README.md ':ignore')
- [ctmm-model](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/ctmm_model_with_data/README.md ':ignore')
- [ctmm-range-dist](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/ctmm_range_dist/README.md ':ignore')
- [ctmm-occ-dist](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/ctmm_occ_dist/README.md ':ignore')

### Deprecations

The following IO types exist for backwards compatibility but are discouraged from use:

- [ctmm-ud-with-data](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/ctmm_ud_with_data/README.md ':ignore') has been split into `ctmm-range-dist` and `ctmm-occ-dist` to better distinguish different types of utilization distributions. Please use those instead.
- [move::moveStack](https://github.com/movestore/cargo-agent-r/blob/main/src/analyzer/move_move_stack/README.md ':ignore'). The move library has been superseded by the move2 library and will eventually be retired. New Apps should be based on the `move2::move2_loc` IO type.

### Relabeled IO types

Some IO types have been relabeled over time. You may still see references to the former labels in existing Apps:

| Current label | Former label |
|---|---|
| `ctmm-telemetry-list` | `ctmm::telemetry.list` |
| `ctmm-model` | `ctmm model with data` |
| `ctmm-ud-with-data` | `ctmm ud with data` |

These changes do not affect the behavior of Apps that use these IO types.

## IO types for Python
- [MovingPandas.TrajectoryCollection](https://github.com/movestore/cargo-agent-python/blob/main/src/analyzer/moving_pandas_trajectory_collection/README.md ':ignore')

## Requesting a new IO type
To extend the functionality of MoveApps, it is possible to request new IO types. If you need a new IO type for your App, please [request a new IO type](https://www.moveapps.org/apps/io-type/request). In the form, please describe your request to us, provide a label and adapt our [R](https://github.com/movestore/cargo-agent-r) or [Python](https://github.com/movestore/cargo-agent-python) cargo agent repository accordingly. In the form, you will also need to provide a link to a pull request of the adapted cargo agent (this option is available in the form after selecting the Runtime Environment). Your IO type request will now be reviewed by a system administrator. Once an administrator has approved your IO type request, it will be available on the MoveApps platform. If it makes sense you can also provide Translator Apps to/from other IO types to widen the usability of your App on MoveApps.

!\> Details on how to request a new IO type and how to adapt the cargo agent be found in the README of the [R](https://github.com/movestore/cargo-agent-r/blob/main/README.md) and [Python](https://github.com/movestore/cargo-agent-python/blob/main/README.md) cargo agents.

<kbd>![](files/ReqNewIOtype_2024.png)</kbd>


# App Categories
When submitting an App, you will be asked to assign one or more Categories to your App. Assigning appropriate Categories to your App ensures that it can easily be found by other users. In the App Browser, Apps can be filtered or searched by their Category. The Categories are currently grouped within the Classes `Location Data`, `Integration`, `Helper`. Check out the [App Browser](https://www.moveapps.org/apps/browser) for a list of all available App Categories.

If your App does not fit into any of the existing Categories, you can request an additional Category in the interface when submitting an App. You will also need to describe why your App does not fit into any existing Category. Your Category request will be reviewed by a system administrator. Once an administrator has approved your request, it will be available on the MoveApps platform and automatically added to your App.


<kbd>![](files/ReqNewCat_2025.png)</kbd>