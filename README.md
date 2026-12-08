# Monte Carlo Experiment (MCE)

Monte Carlo Experiment (MCE) is a declarative description of *Monte Carlo Experiments* including model, runner settings, parameter uncertainty and sampling design.

The current version of this declarative description is `0.1.0`.

## 1. Purpose and scope

An **MCE file** is an XML document that states *what* and *how* to simulate a model under *uncertainty* with *Monte Carlo* methods. It contains information on the simulation settings, which parameters are uncertain and how they are distributed, which signals to record, and how to sample. It contains no results.

The format is the contract between programs.

1) A tool is used to configure the experiment writing the MCE file;
2) A tool is used to run the preconfigured *Monte Carlo* experiment;
3) A tool is used to analyze the results.

The model formats originally in scope are *Modelica*, *Functional Mock-up Interface (FMI)*, and *System Structure and Parameterization (SSP)*. However, it can be extended to further model formats.

An experiment involves a single model, or several models coupled in a co-simulation.

The terms used in this document are defined below.

- An **environment** is one model with its format and its runner.
- A **parameter** is a model input that the experiment sets.
- A **signal** is a time series that the experiment records.
- A **run** is one simulation with one set of parameter values.

## 2. Structure

The structure of the **MCE file** is presented below as a tree, where `?` means optional, `*` means zero or more, and `+` means one or more.

```none
experiment                  name, schemaVersion
├─ provenance?
│  ├─ author?               author of the experiment
│  ├─ date?                 creation date of the MCE file
│  ├─ tool*                 name, version?
│  └─ comment?              free text
├─ simulation
│  └─ environment+          name?
│     ├─ format             name, version?
│     ├─ model              path
│     │  └─ name?           model name
│     ├─ resource*          type, path
│     └─ runner             name, path?
│        └─ setting*        name, value
├─ design                   method, framework?
│  ├─ samples?              number of runs
│  ├─ parameterSamples?     samples of a single parameter (method = grid)
│  ├─ boundary?             boundary included? (yes/no)
│  ├─ seed?                 seed number
│  ├─ path?                 design file (method = file)
│  ├─ start?                first run of the sequence
│  └─ *                     further children, according to framework
├─ recording?
│  ├─ start?                first recorded time
│  ├─ interval?             recording interval
│  └─ interpolation?        recording interpolation
├─ execution?
│  ├─ timeout               maximum duration of one run, in seconds
│  └─ parallel?             number of parallel simulations
├─ syntax?
│  └─ separator             character to access hierarchical levels
├─ parameters
│  ├─ constant*             name
│  │  ├─ value              constant value
│  │  └─ target+            environment?, scope
│  ├─ stochastic*           name
│  │  ├─ distribution       type, distribution parameters
│  │  │  └─ truncation?     lower, upper, probability, or sigma
│  │  ├─ design?            parameter-level design overrides
│  │  └─ target+            environment?, scope
│  ├─ correlated*           grouping of stochastic parameters
│  │  ├─ list               stochastic entries
│  │  └─ distribution       type, correlation parameters
│  └─ derived*              name
│     ├─ expression         equation
│     └─ target+            environment?, scope
└─ signals
   └─ signal*               name
      └─ target             environment?, scope (only one target)
```

## 3. Elements reference

### 3.1 `<experiment>`

`<experiment>` is the root element. `name` labels the experiment. `schemaVersion` is the version of the MCE specification the file conforms to.

### 3.2 `<provenance>` - optional

`<provenance>` is an optional element collecting metadata about the file itself. When present, it is the first child of `<experiment>`. It documents who configured the experiment, when, and with which tools. It has no effect on how the experiment is executed.

In the following table, we describe the child elements.

| Child element | Description |
| --- | --- |
| `author` | Optional. Free text. Author of the experiment. |
| `date` | Optional. Creation date of the MCE file, in ISO 8601 format (`YYYY-MM-DD`). |
| `tool` | Optional and repeatable. Tool used to configure or write the file, with attributes `name` and optional `version`. |
| `comment` | Optional. Free text. |

To conclude this Section, we present the following example of a `<provenance>` element.

```xml
<provenance>
    <author>giampa95</author>
    <date>2026-12-08</date>
    <tool name="MCE-configurator" version="0.3.0"/>
    <comment>Baseline experiment for the sensitivity study.</comment>
</provenance>
```

### 3.3 `<simulation>`

`<simulation>` describes the simulation settings in which each simulation runs. It contains one or more `<environment>` elements, each declaring its model and its runner. The assumption is that the co-simulation settings are already present within the communicating models.

#### 3.3.1 `<environment>`

`<environment>` describes one model environment in which (part of) the experiment runs. It appears once for a single-model experiment, or several times for a co-simulation.

`<environment>` has the `name` attribute to identify itself. This attribute is optional when `<simulation>` contains a single `<environment>`, but it is required and unique when several are declared. `name` is used to reference an environment, e.g., by `<target>`.

In the following table, we describe the default child elements.

| Child element | Description |
| -------------------- | --- |
| `<format>` | Describes the format of the model through the `name` and `version` attributes. Examples of `name` are `modelica`, `fmi`, `ssp`, `spice`. |
| `<model>` | Describes the model through the `path` attribute. The optional child element `name` is needed by formats such as `modelica`, where the model is selected by name. |
| `<resource>` | Optional and repeatable. Format-specific resource of the environment, with attributes `type` and `path`. |
| `<runner>` | Runner that executes the model of this environment (Section 3.3.1.1). |

Model formats may need further resources, which are specific to each environment. They are declared with generic `<resource>` elements: the `type` attribute selects the resource kind from the model format's own vocabulary, and the `path` attribute gives its location. The following table lists some examples.

| Model format | Resource `type` | Description |
| --- | --- | --- |
| `modelica` | `package` | Path for a *Modelica* package. |
| `ssp` | `ssv` | Path for a `.ssv` file, used as baseline values. |

To conclude this Section, we present the following examples of an `<environment>` element.

```xml
<environment name="plant">
  <format name="modelica" version="3.6"/>
  <model path="./models/SpringMass.mo">
    <name>SpringMass</name>
  </model>
  <resource type="package" path="./packages/mechanics/package.mo"/>
  <runner name="OMPython">
    <setting name="startTime" value="0"/>
    <setting name="stopTime" value="10"/>
    <setting name="solver" value="dassl"/>
  </runner>
</environment>
```

```xml
<environment name="controller">
  <format name="fmi" version="2.0"/>
  <model path="./fmus/DriveController.fmu"/>
  <runner name="FMPy">
    <setting name="start_time" value="0"/>
    <setting name="stop_time" value="5"/>
  </runner>
</environment>
```

##### 3.3.1.1 `<runner>`

Every `<environment>` declares exactly one `<runner>`.

`<runner name>` selects the runner that executes the model of its `<environment>`, while `<runner path>` selects the runner's path when needed. `<setting name value>` entries set simulation settings from the runner's own vocabulary and are nested inside `<runner>`.

Examples of runners are presented in the table below.

| Runner name | Model format | Settings |
| --- | --- | --- |
| `OMPython` | `modelica` | `startTime`, `stopTime`, `stepSize`, `tolerance`, `solver`, ... |
| `Rumoca` | `modelica` | `t_end`, `dt`, ... |
| `FMPy` | `fmi` | `start_time`, `stop_time`, `step_size`, `relative_tolerance`, `solver`, ... |
| `OMSimulator` | `ssp`, `fmi` | `startTime`, `stopTime`, `tolerance`, ... |
| `LTspice` | `spice` | `tstart`, `tstop`, `tstep`, ... |
| `python` | any | user-defined |
| `c` / `c++` | any | user-defined |
| `rust` | any | user-defined |

To conclude this Section, we present the following example of a `<runner>` element.

```xml
<runner name="OMPython" path="path/to/runner">
  <setting name="startTime" value="0"/>
  <setting name="stopTime" value="10"/>
  <setting name="solver" value="dassl"/>
</runner>
```

### 3.4 `<design>`

`<design>` describes how the samples of the stochastic parameters are generated. It has the following attributes.

| Attribute | Description |
| --- | --- |
| `method` | Sampling method. Examples are `sobol`, `halton`, `lhs`, `random`, `corners`, `grid`, `file`. |
| `framework` | Optional. Name of the framework whose vocabulary is used to populate `<design>`, e.g., `UQLab`. When it is not specified or is `none`, the generic child elements described in the table below are used. When a `framework` is specified, the children of `<design>` follow that framework's own specification and only that vocabulary is valid inside `<design>`. |

In the following table, we describe the generic child elements, used when no `framework` is specified. They are examples and are kept as general as possible.

| Child element | Description |
| --- | --- |
| `samples` | Number of runs. Not specified when `method` = `grid`. |
| `parameterSamples` | Number of samples of a single parameter. Used when `method` = `grid`. |
| `boundary` | `yes` or `no`. Whether the boundary points are included in the design. |
| `seed` | Optional. Seed number. |
| `path` | Path of the design file. Required when `method` = `file`, not used otherwise. |
| `start` | Optional. Non-negative integer indicating the first run of the sequence. |

With `method` = `corners`, each stochastic parameter takes the lower and upper bounds of its truncation interval (or of its support, for distributions with bounded support). With `method` = `grid`, `<samples>` is not specified and `<parameterSamples>` gives the number of levels of each parameter; the design is the full factorial of those levels. With `method` = `file`, `samples` must equal the number of data rows and the columns must match the stochastic parameter names exactly, in any order. With `method` = `sobol`, a design whose sample count is not a power of two loses its balance properties. With `method` = `lhs`, designs depend on the sample count and cannot be extended by adding runs, therefore the use of `start` does not make sense.

To conclude this Section, we present the following examples of a `<design>` element.

```xml
<design method="sobol" framework="none">
    <samples>1024</samples>
    <seed>42</seed>
</design>
```

```xml
<design method="grid">
    <parameterSamples>5</parameterSamples>
    <boundary>no</boundary>
</design>
```

When a `framework` is specified, `<design>` is populated according to that framework only:

```xml
<design method="sobol" framework="UQLab">
    <!-- children follow the UQLab Sampling vocabulary, not the generic one -->
</design>
```

### 3.5 `<recording>` - optional

`<recording>` is an optional element providing details on recording.

In the following table, we describe the child elements.

| Child element | Description |
| --- | --- |
| `start` | First recorded time. |
| `interval` | Recording interval. |
| `interpolation` | Recording interpolation, used when `interval` differs from the runner's interval. Examples are `linear` or `zoh`. |

Note that these elements are useful when the user needs to save memory space.

To conclude this Section, we present the following example of a `<recording>` element.

```xml
<recording>
    <start>2</start>
    <interval>0.02</interval>
    <interpolation>linear</interpolation>
</recording>
```

### 3.6 `<execution>` - optional

`<execution>` is an optional element providing details on *Monte Carlo* execution.

In the following table, we describe the child elements.

| Child element | Description |
| --- | --- |
| `timeout` | Maximum duration of one run, in seconds. |
| `parallel` | Optional. Positive integer indicating the number of parallel simulations. When it is not declared, the simulations are executed sequentially. |

To conclude this Section, we present the following example of an `<execution>` element.

```xml
<execution>
    <timeout>600</timeout>
    <parallel>8</parallel>
</execution>
```

### 3.7 `<syntax>` - optional

`<syntax>` is an optional element specifying details regarding syntax.

A **scope** is the full address of a variable inside the model. It is specified in the `<target>` of each parameter (Section 3.8) and of each signal (Section 3.9). When several `<environment>` elements are declared, the scope is resolved within the environment referenced by the `environment` attribute of the target.

How the model hierarchy is addressed depends on the model format.

- In the *Modelica* model format, the scope is fully specified by the format's own syntax. Hierarchical internal models and variables are accessed using the `.` character, at any depth of the hierarchy. Examples are `testbench.plant.motor.mass` and `testbench.plant.k[2]`.
- In other model formats, access to the hierarchy is not guaranteed by the format's own syntax. For this reason, a character to access a deeper hierarchical level must be defined. This is done with `separator`.

In particular, `separator` specifies the character used to access the hierarchical levels of the model in the `scope` attributes of all targets defined in the `<parameters>` and `<signals>` sections.

As a side note, the `.` character is not the right choice for every model format. For example, the *SSP* model format may contain variable names with dots. For this reason, the user needs to choose an alternative `separator`, like `:`. Using the latter, a variable `myVariable` of a component `myComponent` can be accessed as `myComponent:myVariable`. An example is given in Section 4.3.

To conclude this Section, we present the following example of a `<syntax>` element.

```xml
<syntax>
    <separator>:</separator>
</syntax>
```

### 3.8 `<parameters>`

`<parameters>` is an element which lists all parameters to be tuned.

There are three kinds of parameters overriding the model's default values.

- **`<constant name>`** is a fixed parameter.
- **`<stochastic name>`** is a random parameter associated with a distribution.
- **`<derived name>`** is a parameter computed from other parameters through its `expression`.

In addition, **`<correlated>`** blocks may appear inside `<parameters>`. They group instructions that declare the dependence among stochastic parameters.

Every parameter has a unique `name` and one or more `<target scope="..."/>`.

- `name` is the identity of the input for every consumer. It becomes the column or dataset name in results and the variable name in analysis libraries, so it must be unique across all parameters and signals (Section 3.9). No two parameters may share a target.
- `<target environment="..." scope="..."/>` elements define the locations of the values to override. The syntax of `scope` is described in Section 3.7.
  - A parameter with several targets applies the same value to several places.
  - Every target must exist in the model and be settable.
  - The `environment` attribute names the environment the target refers to, and precedes `scope`. When `<simulation>` declares a single `<environment>`, it is optional and defaults to it; when several environments are declared, every target must specify one.

#### 3.8.1 `<constant>`

`<constant name="...">` is a fixed parameter overriding the model's default value(s) with the one given by its `<value>` child element.

An example of a `<constant>` parameter is presented below.

```xml
<constant name="w_fixed">
  <value>250</value>
  <target scope="SpringMass.w"/>
</constant>
```

#### 3.8.2 `<stochastic>`

`<stochastic name="...">` is a random variable parameter with a `<distribution>`, sampled at each *Monte Carlo* run, that overrides the model's default value/values.

A `<stochastic>` parameter may additionally contain a `<design>` element with parameter-level overrides of the experiment-level `<design>` settings, e.g., `parameterSamples` and `boundary`, as reported in the example below.

```xml
<stochastic name="damping">
  <distribution type="normal">
    <mean>0.5</mean>
    <sigma>0.05</sigma>
    <truncation>
      <sigma>3</sigma>
    </truncation>
  </distribution>
  <design>
    <parameterSamples>3</parameterSamples>
    <boundary>yes</boundary>
  </design>
  <target scope="SpringMass.d"/>
</stochastic>
```

##### 3.8.2.1 `<distribution>`

`<distribution>` is an element which defines a distribution with its own parameters. The distribution family is selected by the `type` attribute. The generic vocabulary is illustrative and can be extended; when a `framework` is used, the distribution names and parameters follow that framework's vocabulary. The tables below report examples of the generic vocabulary.

###### 3.8.2.1.1 Continuous `<distribution>`

The table below reports examples of continuous distributions with their parameters.

| `type` | Parameters |
| --- | --- |
| `uniform` | `min`, `max` |
| `normal` | `mean`, `sigma` |
| `lognormal` | `mu`, `sigma` |
| `exponential` | `lambda` |
| `gamma` | `a`, `b` |
| `weibull` | `lambda`, `k` |
| `gumbel` | `mu`, `sigma` |
| `gumbel_min` | `mu`, `sigma` |
| `frechet` | `alpha`, `s`, `m` |
| `triangular` | `min`, `mode`, `max` |
| `beta` | `min`, `max`, `alpha`, `beta` |

An example using a named continuous `<distribution>` is presented below.

```xml
<stochastic name="cost">
    <distribution type="uniform">
        <min>1</min>
        <max>5</max>
    </distribution>
    <target scope="component.cost"/>
</stochastic>
```

Instead of the default parameters, a distribution can also be specified by its moments (e.g., mean and standard deviation), given by the `<mean>` and `<std>` elements. The default parameters are then derived from them.

###### 3.8.2.1.2 Discrete `<distribution>`

The table below reports examples of discrete distributions.

| `type` | Parameters |
| --- | --- |
| `bernoulli` | `p` |
| `binomial` | `n`, `p` |
| `poisson` | `lambda` |
| `geometric` | `p` |

An example using a named discrete `<distribution>` is presented below.

```xml
<stochastic name="defects">
  <distribution type="poisson">
    <lambda>2.5</lambda>
  </distribution>
  <target scope="qc.ndefects"/>
</stochastic>
```

As for continuous distributions, a discrete distribution can also be specified by its moments, using the same `<mean>` and `<std>` elements. The default parameters are then derived from them.

A discrete distribution can also be defined as `categorical`, with several `<outcome>` elements, each defined by `value` and `probability`. An example is reported below.

```xml
<stochastic name="gear">
  <distribution type="categorical">
    <outcome value="1" probability="0.2"/>
    <outcome value="2" probability="0.5"/>
    <outcome value="3" probability="0.3"/>
  </distribution>
  <target scope="gearbox.ratio"/>
</stochastic>
```

##### 3.8.2.2 `<correlated>`

`<correlated>` is a grouping instruction that expresses the dependence (correlation) between stochastic parameters. One `<correlated>` element has the following fixed two-part structure.

- `<list>` that lists all the parameters to be correlated.
- `<distribution>` that collects all the information regarding the correlation.

An example of `<correlated>` element definition is presented below.

```xml
<correlated>
  <list>
    <stochastic name="R1"/>
    <stochastic name="R2"/>
  </list>
  <distribution type="gaussian">
    <rho>0.7</rho>
  </distribution>
</correlated>
```

###### 3.8.2.2.1 `<list>`

Each entry inside `<list>` is a `<stochastic>` element that can be defined in one of the following ways.

- As a reference, with an empty `<stochastic>` element that refers to a top-level declaration made earlier in `<parameters>`.
- As a definition, with a fully specified `<stochastic>` element containing its `<distribution>` and `<target>`, exactly as it would appear at top level.

Examples of these two alternative definitions are reported below.

```xml
<stochastic name="R1">
    <distribution type="normal">
        <mean>10</mean>
        <sigma>1</sigma>
    </distribution>
    <target scope="motor.R"/>
</stochastic>
<stochastic name="R2">
    <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
    </distribution>
    <target scope="generator.R"/>
</stochastic>
<correlated>
  <list>
    <stochastic name="R1"/>
    <stochastic name="R2"/>
  </list>
  <distribution type="gaussian">
    <rho>0.7</rho>
  </distribution>
</correlated>
```

```xml
<correlated>
  <list>
    <stochastic name="R1">
        <distribution type="normal">
            <mean>10</mean>
            <sigma>1</sigma>
        </distribution>
        <target scope="motor.R"/>
    </stochastic>
    <stochastic name="R2">
        <distribution type="normal">
            <mean>20</mean>
            <sigma>2</sigma>
        </distribution>
        <target scope="generator.R"/>
    </stochastic>
  </list>
  <distribution type="gaussian">
    <rho>0.7</rho>
  </distribution>
</correlated>
```

###### 3.8.2.2.2 The correlation `<distribution>`

The table below reports examples of correlation distributions with their parameters. More types can be added, following the same pattern.

| `type` | Parameters |
| --- | --- |
| `independent` | none |
| `gaussian` | `rho` or `matrix` |
| `t` | `rho` or `matrix`, `dof` |
| `clayton` | `theta` |
| `frank` | `theta` |
| `gumbel` | `theta` |

Examples of correlation distributions defined with the `gaussian` type are presented below. The correlation can be specified by a single off-diagonal value, a sparse list of pairs, or the full matrix.

- Gaussian distribution specifying a single off-diagonal value.

```xml
<distribution type="gaussian">
    <rho>0.7</rho>
</distribution>
```

- Gaussian distribution specifying the matrix in sparse form.

```xml
<distribution type="gaussian">
  <rho name1="R1" name2="R2" value="0.7"/>
  <rho name1="R1" name2="R3" value="0.4"/>
</distribution>
```

- Gaussian distribution specifying the full matrix.

```xml
<distribution type="gaussian">
    <matrix>1 0.7 0.4; 0.7 1 0.2; 0.4 0.2 1</matrix>
</distribution>
```

###### 3.8.2.2.3 Vine copulas (`cvine`, `dvine`, `rvine`)

Vine copulas are a special case of the correlation `<distribution>`. The `type` is one of `cvine`, `dvine` or `rvine`. The vine order is the order in which the parameters appear in `<list>`, so no separate order element is needed. The pair copulas are declared tree by tree with nested `<tree>` elements, each containing `<pair>` elements. Each `<pair>` references the two involved parameters with the same empty `<stochastic name="..."/>` syntax used in `<list>`, and carries its own nested `<distribution>` with the pair copula `type` and parameters, using the same vocabulary as the correlation table above (e.g., `independent`, `gaussian` with `rho`, `t` with `rho` and `dof`, `clayton`, `frank`, `gumbel` with `theta`), plus an optional `<rotation>` child of that `<distribution>` (`0`, `90`, `180` or `270`, default `0`).

```xml
<correlated>
  <list>
    <stochastic name="R1"/>
    <stochastic name="R2"/>
    <stochastic name="R3"/>
  </list>
  <distribution type="cvine">
    <tree>
      <pair>
        <stochastic name="R1"/>
        <stochastic name="R2"/>
        <distribution type="clayton">
          <theta>0.8</theta>
        </distribution>
      </pair>
      <pair>
        <stochastic name="R1"/>
        <stochastic name="R3"/>
        <distribution type="gumbel">
          <theta>1.2</theta>
          <rotation>90</rotation>
        </distribution>
      </pair>
    </tree>
    <tree>
      <pair>
        <stochastic name="R2"/>
        <stochastic name="R3"/>
        <distribution type="gaussian">
          <rho>0.3</rho>
        </distribution>
      </pair>
    </tree>
  </distribution>
</correlated>
```

##### 3.8.2.3 `<truncation>`

A special child element of `<distribution>` is `<truncation>`. It limits the selected distribution to a closed interval, which may be bounded on one side only. `<truncation>` is allowed on any distribution, bounded or not.

- For **continuous** distributions, `lower`/`upper` define the truncation interval $[x_{min}, x_{max}]$. As an alternative, `probability` and `sigma` can be used for symmetric distributions to indicate a truncation symmetric around the distribution mean $\mu$.
  - `probability` is the probability mass retained by the truncation, a value between 0 and 1. For example, `0.997` retains the central 99.7% of a `normal` distribution, which is approximately the interval $\mu \pm 3\sigma$.
  - `sigma` is a positive value $n$ giving the half-width of the interval in units of the standard deviation $\sigma$ of the distribution, so that the interval is $[\mu - n\sigma, \mu + n\sigma]$.
- For **discrete** distributions, `lower`/`upper` select the allowed outcomes. Outcomes outside the bounds are dropped and the remaining probabilities are renormalized.

For a truncated continuous distribution with cumulative function $F$ and truncation interval $[x_{min}, x_{max}]$, a value $u$ drawn from the uniform distribution on $[0,1]$ is mapped as

$$
x = {F}^{-1}\left[ {F}(x_{min}) + u \cdot \left( {F}(x_{max}) - {F}(x_{min}) \right) \right].
$$

This is also valid for distributions with closed and bounded support, where $[x_{min}, x_{max}]$ is the support itself.

To conclude this Section, we list several examples of how `<truncation>` is declared.

```xml
<truncation>
    <lower>85</lower>
    <upper>120</upper>
</truncation>
```

```xml
<truncation>
    <lower>85</lower>
</truncation>
```

```xml
<truncation>
    <sigma>3</sigma>
</truncation>
```

```xml
<truncation>
    <probability>0.997</probability>
</truncation>
```

#### 3.8.3 `<derived>`

`<derived name="...">` is a derived parameter with an `<expression>` referencing, in braces, the name of any earlier `<constant>`, `<stochastic>` or `<derived>` parameter.

An example of a `<derived>` definition is presented below.

```xml
<stochastic name="T_c">
  <distribution type="normal">
    <mean>200</mean>
    <sigma>5</sigma>
  </distribution>
  <target scope="controller.Tref"/>
</stochastic>

<derived name="T_k">
  <expression>{T_c} + 273.15</expression>
  <target scope="plant.TrefK"/>
</derived>
```

### 3.9 `<signals>`

`<signals>` is an element which lists all signals to be recorded.

Every signal has a unique `name` and exactly one `<target environment="..." scope="..."/>`.

The `environment` attribute names the environment the target refers to, and precedes `scope`. When `<simulation>` declares a single `<environment>`, it is optional and defaults to it; when several environments are declared, every target must specify one.

A parameter recorded as a signal is legal but constant.

An example of a `<signals>` definition is presented below.

```xml
<signals>
  <signal name="position"><target scope="SpringMass.x"/></signal>
  <signal name="velocity"><target scope="SpringMass.v"/></signal>
</signals>
```

## 4. Examples

In this Section, we present some examples of **MCE files**.

### 4.1 Minimal example with *FMI 2.0* format and *FMPy* runner

```xml
<experiment schemaVersion="0.1.0" name="VanDerPol">
  <simulation>
    <environment>
      <format name="fmi" version="2.0"/>
      <model path="./models/VanDerPol.fmu"/>
      <runner name="FMPy">
        <setting name="start_time" value="0"/>
        <setting name="stop_time" value="20"/>
      </runner>
    </environment>
  </simulation>
  <design method="sobol" framework="none">
    <samples>1024</samples>
  </design>
  <parameters>
    <stochastic name="mu">
      <distribution type="normal">
        <mean>1</mean>
        <sigma>0.1</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="mu"/>
    </stochastic>
  </parameters>
  <signals>
    <signal name="x0">
      <target scope="x0"/>
    </signal>
  </signals>
</experiment>
```

### 4.2 Example with *Modelica* format and *OMPython* runner

```xml
<experiment schemaVersion="0.1.0" name="SpringMass">
  <simulation>
    <environment>
      <format name="modelica"/>
      <model path="./models/SpringMass.mo">
        <name>SpringMass</name>
      </model>
      <resource type="package" path="./packages/mechanics/package.mo"/>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="10"/>
        <setting name="tolerance" value="1e-06"/>
        <setting name="stepSize" value="0.02"/>
        <setting name="solver" value="dassl"/>
      </runner>
    </environment>
  </simulation>
  <design method="halton">
    <samples>50</samples>
  </design>
  <recording>
    <start>2</start>
    <interval>0.02</interval>
  </recording>
  <execution>
    <timeout>600</timeout>
  </execution>
  <parameters>
    <stochastic name="mass">
      <distribution type="uniform">
        <min>8</min>
        <max>12</max>
      </distribution>
      <target scope="SpringMass.m"/>
    </stochastic>
    <stochastic name="damping">
      <distribution type="normal">
        <mean>0.5</mean>
        <sigma>0.05</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="SpringMass.d"/>
    </stochastic>
    <stochastic name="stiff">
      <distribution type="normal">
        <mean>100</mean>
        <sigma>5</sigma>
        <truncation>
          <lower>85</lower>
          <upper>120</upper>
        </truncation>
      </distribution>
      <target scope="SpringMass.k"/>
    </stochastic>
    <constant name="w_fixed">
      <value>250</value>
      <target scope="SpringMass.w"/>
    </constant>
  </parameters>
  <signals>
    <signal name="position">
      <target scope="SpringMass.x"/>
    </signal>
    <signal name="velocity">
      <target scope="SpringMass.v"/>
    </signal>
  </signals>
</experiment>
```

### 4.3 Example with *SSP* format and *OMSimulator* runner

```xml
<experiment schemaVersion="0.1.0" name="engine">
  <simulation>
    <environment>
      <format name="ssp" version="2.0"/>
      <model path="./models/engine.ssp"/>
      <resource type="ssv" path="./nominalParameters.ssv"/>
      <runner name="OMSimulator">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="10"/>
        <setting name="stepSize" value="0.001"/>
      </runner>
    </environment>
  </simulation>
  <design method="file">
    <samples>8</samples>
    <path>./designs/unit8.csv</path>
  </design>
  <recording>
    <interval>0.02</interval>
  </recording>
  <syntax>
    <separator>:</separator>
  </syntax>
  <parameters>
    <stochastic name="mu">
      <distribution type="normal">
        <mean>1.2</mean>
        <sigma>0.1</sigma>
        <truncation>
          <probability>0.997</probability>
        </truncation>
      </distribution>
      <target scope="oscillator:mu"/>
      <target scope="sub.osc2:mu"/>
    </stochastic>
    <stochastic name="restitution">
      <distribution type="normal">
        <mean>0.8</mean>
        <sigma>0.05</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="ball:e"/>
    </stochastic>
    <stochastic name="gravity">
      <distribution type="uniform">
        <min>-10.3005</min>
        <max>-9.3195</max>
      </distribution>
      <target scope="ball:g"/>
    </stochastic>
  </parameters>
  <signals>
    <signal name="height">
      <target scope="ball:h"/>
    </signal>
    <signal name="oscillator_x0">
      <target scope="oscillator:x0"/>
    </signal>
  </signals>
</experiment>
```

### 4.4 Example with correlated parameters and a derived parameter

```xml
<experiment schemaVersion="0.1.0" name="Drive">
  <simulation>
    <environment>
      <format name="modelica"/>
      <model path="./models/Drive.mo">
        <name>Drive</name>
      </model>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="5"/>
      </runner>
    </environment>
  </simulation>
  <design method="sobol">
    <samples>512</samples>
    <seed>42</seed>
  </design>
  <parameters>
    <stochastic name="R1">
      <distribution type="normal">
        <mean>10</mean>
        <sigma>1</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="Drive.motor.R"/>
    </stochastic>
    <stochastic name="R2">
      <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target scope="Drive.generator.R"/>
    </stochastic>
    <correlated>
      <list>
        <stochastic name="R1"/>
        <stochastic name="R2"/>
      </list>
      <distribution type="gaussian">
        <rho>0.7</rho>
      </distribution>
    </correlated>
    <derived name="R_total">
      <expression>{R1} + {R2}</expression>
      <target scope="Drive.Rtot"/>
    </derived>
  </parameters>
  <signals>
    <signal name="speed">
      <target scope="Drive.w"/>
    </signal>
  </signals>
</experiment>
```

### 4.5 Example with a *grid* design, a parameter-level override and a vine copula

```xml
<experiment schemaVersion="0.1.0" name="GridDrive">
  <simulation>
    <environment>
      <format name="modelica"/>
      <model path="./models/Drive.mo">
        <name>Drive</name>
      </model>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="5"/>
      </runner>
    </environment>
  </simulation>
  <design method="grid" framework="none">
    <parameterSamples>4</parameterSamples>
    <boundary>no</boundary>
  </design>
  <parameters>
    <stochastic name="R1">
      <distribution type="uniform">
        <min>8</min>
        <max>12</max>
      </distribution>
      <target scope="Drive.motor.R"/>
    </stochastic>
    <stochastic name="R2">
      <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <design>
        <parameterSamples>8</parameterSamples>
        <boundary>yes</boundary>
      </design>
      <target scope="Drive.generator.R"/>
    </stochastic>
    <stochastic name="damping">
      <distribution type="uniform">
        <min>0.1</min>
        <max>0.5</max>
      </distribution>
      <target scope="Drive.d"/>
    </stochastic>
    <correlated>
      <list>
        <stochastic name="R1"/>
        <stochastic name="R2"/>
      </list>
      <distribution type="cvine">
        <tree>
          <pair>
            <stochastic name="R1"/>
            <stochastic name="R2"/>
            <distribution type="clayton">
              <theta>1.5</theta>
            </distribution>
          </pair>
        </tree>
      </distribution>
    </correlated>
  </parameters>
  <signals>
    <signal name="speed">
      <target scope="Drive.w"/>
    </signal>
  </signals>
</experiment>
```

### 4.6 Example with a co-simulation and provenance metadata

```xml
<experiment schemaVersion="0.1.0" name="DriveCS">
  <provenance>
    <author>giampa95</author>
    <date>2026-12-08</date>
    <tool name="MCE-configurator" version="0.3.0"/>
    <comment>Co-simulation of the drive with its controller.</comment>
  </provenance>
  <simulation>
    <environment name="plant">
      <format name="modelica"/>
      <model path="./models/Drive.mo">
        <name>Drive</name>
      </model>
      <runner name="OMPython">
        <setting name="startTime" value="0"/>
        <setting name="stopTime" value="5"/>
      </runner>
    </environment>
    <environment name="controller">
      <format name="fmi" version="2.0"/>
      <model path="./fmus/DriveController.fmu"/>
      <runner name="FMPy">
        <setting name="start_time" value="0"/>
        <setting name="stop_time" value="5"/>
      </runner>
    </environment>
  </simulation>
  <design method="sobol">
    <samples>512</samples>
    <seed>42</seed>
  </design>
  <parameters>
    <stochastic name="R1">
      <distribution type="normal">
        <mean>10</mean>
        <sigma>1</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target environment="plant" scope="Drive.motor.R"/>
    </stochastic>
    <stochastic name="R2">
      <distribution type="normal">
        <mean>20</mean>
        <sigma>2</sigma>
        <truncation>
          <sigma>3</sigma>
        </truncation>
      </distribution>
      <target environment="plant" scope="Drive.generator.R"/>
    </stochastic>
    <constant name="Kp">
      <value>2.5</value>
      <target environment="controller" scope="kp"/>
    </constant>
    <derived name="R_total">
      <expression>{R1} + {R2}</expression>
      <target environment="plant" scope="Drive.Rtot"/>
    </derived>
  </parameters>
  <signals>
    <signal name="speed">
      <target environment="plant" scope="Drive.w"/>
    </signal>
  </signals>
</experiment>
```

## 5. Limitations and further development

- Future versions need to be better aligned with leading general-purpose Uncertainty Quantification frameworks. Examples are UQLab, OpenTURNS, UQpy, Sandia Dakota, PyTUQ, SALib, Chaospy, PyMC.
- Array elements are not yet specified for general model formats. Note that in *Modelica* arrays are addressed as scalars with their own syntax, e.g., as `k[2]`.
- Generic runners, such as `python`, `c` / `c++` and `rust`, are not yet specified.
