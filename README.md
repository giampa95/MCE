# Monte Carlo Experiment (MCE)

Monte Carlo Experiment (MCE) is a declarative description of *Monte Carlo Experiments* including model, runner settings, parameters uncertainty and sampling design.

The current version of this declarative description is `dev-0.0.3`.

## 1. Purpose and scope

An **MCE file** is an XML document that states *what* and *how* to simulate a model under *uncertainty* with *Monte Carlo* methods. It contains indications on simulation settings, which input signals are uncertain and how they are distributed, which signals to record, and how to sample. It contains no results.

The format is the contract between programs.

1) A tool is used to configure the experiment writing the MCE file;
2) A tool is used to run the preconfigured *Monte Carlo* experiment;
3) A tool is used to analyse the results.

The format of models were originally in scope are *Modelica*, *FMI 2.0*, *FMI 3.0* and *SSP* systems. However, this is extended to further models format.

The terms defined in this document are reported below.

- A **parameter** is a model input that the experiment sets.
- A **signal** is a time series that the experiment records.
- A **run** is one simulation with one set of parameter values.

## 2. Structure

The structure of the **MCE file** is presented below in the tree, where `?` means optional, `*` means zero or more, and `+` means one or more.

``` none
experiment                  name, schemaVersion
├─ environment              
│  ├─ format                name, version
│  ├─ model                 name, path
|  └─ *                                           
├─ simulation              
│  └─ runner                name, path?
│     └─ setting*           name, value
├─ design                   
│  ├─ method                sampling method
│  ├─ samples               number of runs
│  ├─ seed?                 seed number
│  ├─ path?                 design file, required when method = file
│  └─ start?                first run of the sequence
├─ recording?               
│  ├─ start                 first recorded time
│  ├─ interval              recording interval
│  └─ interpolation         recording interpolation
├─ execution?               
│  ├─ timeout               maximum duration of one run, in seconds
│  └─ parallel?             number of parallel simulations
├─ syntax?                  
│  └─ separator             character to access hierarchical levels
├─ parameters              
│  ├─ constant*             name
│  │  ├─ value              constant value
│  │  └─ target+            scope 
│  ├─ stochastic*           name
│  │  ├─ distribution       type, distribution parameters
│  │  └─ target+            scope 
│  ├─ correlated*           grouping of stochastic parameters 
│  │  ├─ list               stochastic entries
│  │  └─ distribution       type, correlation parameters 
│  └─ derived*              name
│     ├─ expression         equation
│     └─ target+            scope 
├─ signals
│  └─ signal*               name
│     └─ target             scope (only one target)
```

## 3. Elements reference

### 3.1 `<experiment>`

`<experiment>` is the root element. `name` labels the experiment.  `schemaVersion` is the version of the MCE specification the file conforms to.

### 3.2 `<environment>`

`<environment>` describes the model environment in which each simulation runs.

In the following table, we describe the child elements.

| Child element | Description |
| --- | --- |
| `<format> name` | Model format. Examples are `modelica`, `fmi`, `ssp`, `spice`. |
| `<format> version` | Version of the *format standard*. |
| `<model> path` | Model path. |
| `<model> name` | Model name. |

Sometimes, we may need of further child elements that depend on the *model format*. The following table lists some examples.

| Model format | Child element | Description |
| --- | --- | --- |
| `modelica` | `<package> path` | Path for a *Modelica* package. |
| `ssp` | `<ssv> path` | Path for a `.ssv` file, used as baseline values. |

To conclude this Section, we present the following example of an `<environment>` element.

```xml
<environment>
  <format name="modelica" version="3.6"/>
  <model path="./models/SpringMass.mo" name="SpringMass"/>
  <package path="./packages/mechanics/package.mo"/>
</environment>
```

### 3.3 `<simulation>`

`<simulation>` describes the simulation settings in which each simulation runs.

A `<runner name>` element selects the runner that executes the model, while `<runner path>` selects the runner's path when needed. `<setting name value>` entries set simulation settings from runner's own vocabulary and are nested inside `<runner>`.

Examples of model's runners are presented in the table below.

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

To conclude this Section, we present the following example of a `<simulation>` element.

```xml
<simulation>
  <runner name="OMPython" path="path/to/runner">
    <setting name="startTime" value="0"/>
    <setting name="stopTime" value="10"/>
    <setting name="solver" value="dassl"/>
  </runner>
</simulation>
```

### 3.4 `<design>`

`<design>` describes how the samples of the stochastic parameters are generated.

In the following table, we describe the child elements.

| Child element | Description |
| --- | --- |
| `method` | Sampling method. Examples are `sobol`, `halton`, `lhs`, `random`, `corners`, `file`. |
| `samples` | Number of runs. |
| `seed` | Optional. Seed number. |
| `path` | Optional. Required when `method` = `file`. |
| `start` | Optional. Non-negative integer indicating the first run of the sequence. |

With `method` =`corners`, each stochastic parameter takes its lower and upper coverage bound. With `method` = `file`, `samples` must equal the number of data rows and the columns must match the stochastic parameter names exactly, in any order. With `method` = `sobol`, design whose sample count is not a power of two loses its balance properties. With `method` = `lhs`, designs depend on the sample count and cannot be extended by adding runs, therefore the use of `start` does not make sense.

To conclude this Section, we present the following example of a `<design>` element.

```xml
<design>
    <method>sobol</method> 
    <samples>1024</samples> 
    <seed>42</seed>
</design>
```

### 3.5 `<recording>` - optional

`<recording>` is an optional element providing details on recording.

In the following table, we describe the child elements.

| Child element | Description |
| --- | --- |
| `start` | First recorded time. |
| `interval` | Recording interval. |
| `interpolation` | Recording interpolation when `interval` is different from the interval of the runner. Examples are `linear` or `zoh`. |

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

To conclude this Section, we present the following example of a `<execution>` element.

```xml
<execution>
    <timeout>600</timeout>
    <parallel>8</parallel>
</execution>
```

### 3.7 `<syntax>` - optional

`<syntax>` is an optional element specifying details regarding syntax.

In particular, `separator` specifies a character to access to model hierarchical level for `scope` defined in `<parameters>` Section and `<signals>` Section. 

To conclude this Section, we present the following example of a `<syntax>` element.

```xml
<syntax>
    <separator>:</separator>
</syntax>
```

### 3.8 `<parameters>`

`<parameters>` is an element which lists all parameters to be tuned.

There are three kinds of parameters overriding the model's default ones.

- **`<constant name>`** is a constant fixed parameter.
- **`<stochastic name>`** is a random parameter associated to a distribution. 
- **`<derived name>`** is a parameter computed from other parameters through its `expression`.

In addition, **`<correlated>`** blocks may appear inside `<parameters>`. They group instructions that declare the dependence among stochastic parameters.

Every parameter has a unique `name` and one or more `<target scope="..."/>`.

- `name` is the identity of the input for every consumer. It becomes the column or dataset name in results and the variable name in analysis libraries, so it must be unique across all parameters and signals (Section 3.10). No two parameters may share a target.
- `<target scope="..."/>` define the locations of the values to override.
  - A parameter with several targets applies the same value to several places. 
  - Every target must exist in the model and be settable.

#### 3.8.1 `<constant>`

`<constant name="...">` is a fixed parameter overriding the model's default value/values with `value`.

An example of `<constant>` parameter is presented below.

```xml
<constant name="w_fixed">
  <value>250</value>
  <target scope="SpringMass.w"/>
</constant>
```

#### 3.8.2 `<stochastic>`

`<stochastic name="...">` is a random variable parameter with a `<distribution>`, sampled at each *Monte Carlo* run, that overrides the model's default value/values.

##### 3.8.2.1 `<distribution>`

`<distribution>` is an element which defines a distribution with its own attributes. The distribution family is selected by the `type` attribute.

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

An example using named continuous `<distribution>`  is presented below.

```xml
<stochastic name="cost">
    <distribution type="uniform">
        <min>1</min>
        <max>5</max>
    </distribution>
    <target scope="component.cost"/>
</stochastic>
```

###### 3.8.2.1.2 Discrete `<distribution>`

The table below reports examples of discrete distributions.

| `type` | Parameters |
| --- | --- |
| `bernoulli` | `p` |
| `binomial` | `n`, `p` |
| `poisson` | `lambda` |
| `geometric` | `p` |

An example using named discrete `<distribution>` is presented below.

```xml
<stochastic name="defects">
  <distribution type="poisson"> 
    <lambda>2.5</lambda>
  </distribution>
  <target scope="qc.ndefects"/>
</stochastic>
```

A discrete distribution can be also defined as `categorical` with  several `outcome` defined with `value` and `probability`. An example is reported below.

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

##### 3.8.2.2.1 `<list>`

Each entry inside `<list>` is a `<stochastic>` element that can be define in one of the following ways.

- As reference with an empty `stochastic`, referring to a top-level declaration made earlier in `<parameters>`.
- As definition with a full detailed `stochastic` with its `<distribution>` and `<target>`, exactly as it would appear at top level.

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

The table below reports examples of correlation distributions with their parameters.

| `type` | Parameters |
| --- | --- |
| `gaussian` | `rho` or `matrix`  |

Examples of definition of correlation distributions using `gaussian` distribution are presented below. It can be defined by specifying off-diagonal value, sparse matrix, or full matrix, or sparse matrix.

- Gaussian distribution directly specifying off-diagonal value.

```xml
<distribution type="gaussian">
    <rho>0.7</rho> 
</distribution>
```

- Gaussian distribution directly specifying matrix as sparse.

```xml
<distribution type="gaussian">
  <rho name1="R1" name2="R2" value="0.7"/>
  <rho name1="R1" name2="R3" value="0.4"/>
</distribution>
```

- Gaussian distribution directly specifying matrix.

```xml
<distribution type="gaussian">
    <matrix>1 0.7 0.4; 0.7 1 0.2; 0.4 0.2 1</matrix>
</distribution>
```

##### 3.8.2.3 `<truncation>`

A special child element of `<distribution>` is `<truncation>`. It limits the selected distribution to a closed and bounded interval. `<truncation>` is allowed on any distribution, bounded or not.

- For **continuous** distributions, `lower`/`upper` define the truncation interval $[x_{min}, x_{max}]$. As alternative, `probability` and `sigma` can also be used for symmetric distributions to indicate symmetric truncation to distribution mean.
- For **discrete** distributions, `lower`/`upper` select the allowed outcomes. Outcomes outside the bounds are dropped and the remaining probabilities are renormalized.

For a truncated continuous distribution with cumulative function $F$ and truncation interval $[x_{min}, x_{max}]$, the value $u$ extracted in the uniform distribution with interval $[0,1]$, and it is mapped as

$$
x = {F}^{-1}\left[ {F}(x_{min}) + u \cdot \left( {F}(x_{max}) - {F}(x_{min}) \right) \right].
$$

This is also valid for distributions with closed and bounded support, where $[x_{min}, x_{max}]$ is the support itself.

To conclude this Section, we list several examples of how `truncation` is declared.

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


#### 3.8.3 `<derived>`

`<derived name="...">` is a derived parameter with an `<expression>` referencing any earlier `constant`, `stochastic`, or `derived` name in braces.

An example of  definition is presented below.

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

Every signal has a unique `name` and exactly one `<target scope="..."/>`.

A parameter recorded as a signal is legal but constant.

An example of `<signals>` definition is presented below.

```xml
<signals>
  <signal name="position"><target scope="SpringMass.x"/></signal>
  <signal name="velocity"><target scope="SpringMass.v"/></signal>
</signals>
```


## 4. Scope syntax

A **scope** is the full address of a variable inside the model. It is specified for each of the `<parameters>` and `<signals>`.

In *Modelica* `model format`, the scope is fully specified with its own syntax. The user can access to hierarchical internal models and variables using the `.` character. This can be used to access to multiple level of hierarchy. Examples are `testbench.plant.motor.mass`, `testbench.plant.k[2]`.

In other model format, the access to hierarchical is not guaranteed by own syntax. For this reason, we need to define a character to access to a deeper hierarchical level. This is done with `syntax separator`, presented in Section 3.7.

As side note, the `.` character is not the right choice for every `model format`. For example, *SSP* `model format` may contain variable names with dots. For this reason, the user needs to choose an alternative `separator` like `:`. Using the latter, a variable `myVariable` can be accessed as `myComponent:myVariable`.

## 5. Examples

In this Section, we present some examples of **MCE files**.

### 5.1 Minimal example with *FMI 2.0* format and *FMPy runner*

 ```xml
<experiment schemaVersion="0.0.3" name="VanDerPol">
  <environment>
    <format name="fmi" version="2.0"/>
    <model path="models/VanDerPol.fmu"/>
  </environment>
  <simulation>
    <runner name="FMPy">
      <setting name="start_time" value="0"/>
      <setting name="stop_time" value="20"/>
    </runner>
  </simulation>
  <design>
    <method>sobol</method>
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
      <target scope="x0"/></signal>
  </signals>
</experiment>
```

### 5.2 Example with *Modelica* format and *OMPython* runner

```xml
<experiment schemaVersion="0.0.3" name="SpringMass">
  <environment>
    <format name="modelica"/>
    <model path="./models/SpringMass.mo" name="SpringMass"/>
    <package path="./packages/mechanics/package.mo"/>
  </environment>
  <simulation>
    <runner name="OMPython">
      <setting name="startTime" value="0"/>
      <setting name="stopTime" value="10"/>
      <setting name="tolerance" value="1e-06"/>
      <setting name="stepSize" value="0.02"/>
      <setting name="solver" value="dassl"/>
    </runner>
  </simulation>
  <design>
    <method>halton</method>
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

### 5.3 Example with *SSP* format and *OMSimulator* runner

```xml
<experiment schemaVersion="0.0.3" name="engine">
  <environment>
    <format name="ssp" version="2.0"/>
    <model path="models/engine.ssp"/>
    <ssv path="nominalParameters.ssv"/>
  </environment>
  <simulation>
    <runner name="OMSimulator">
      <setting name="startTime" value="0"/>
      <setting name="stopTime" value="10"/>
      <setting name="stepSize" value="0.001"/>
    </runner>
  </simulation>
  <design>
    <method>file</method>
    <samples>8</samples>
    <path>designs/unit8.csv</path>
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

### 5.4 Example with correlated parameters and a derived parameter

```xml
<experiment schemaVersion="0.0.3" name="Drive">
  <environment>
    <format name="modelica"/>
    <model path="./models/Drive.mo" name="Drive"/>
  </environment>
  <simulation>
    <runner name="OMPython">
      <setting name="startTime" value="0"/>
      <setting name="stopTime" value="5"/>
    </runner>
  </simulation>
  <design>
    <method>sobol</method>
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

## 6. Limitations and further development

- No specification for array elements. Note that in *Modelica* arrays are addressed as scalars with its own syntax e.g., as `k[2]`.
- No specification for generic runners such as `python`,  `c` / `c++` and `rust`.
- Do not consider co-simulation of models. Future version may include the possibility to manage multiple models in a co-simulation environment, potentially with different modeling format using different runners. Each model simulated must indicate its runner with its settings, furthermore parameters and signals should add reference to model. Additionally, information about the co-simulation environment can be required e.g., each pair of communicating models must specify a communication model.
- Review of features for parameters correlation is needed. For example, vine copulas may be included in future version.
- Discussions regarding the endpoint policy i.e., never sampling $u = 0$ or $u = 1$ exactly, are needed. This feature could be included as an implementation detail of `<design>`.
