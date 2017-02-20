Create a local copy of the XCP Engine.
```
git clone https://github.com/PennBBL/xcpEngine.git
```

Edit your `.bash_profile` to include:
```
export XCPEDIR={the directory where you installed XCP}
```

[@rastko add example XCPEDIR here ]

[@rastko add sourcing step here]


Reset the XCP global settings.
```
./xcpReset
```

Begin design setup.
```
./xcpConfig
```

[@rastko can probably remove "what kind of analysis are you doing?" if have an example design file]

[@rastko need to clean up modules that we don't support]

Example cohort path:
```
/data/joy/BBL-extend/xcpWorkshop/config/cohort.csv
```

Template:
```
/data/joy/BBL-extend/xcpWorkshop/input/template/PNCtemplate2mm.nii.gz
```

[@rastko prob supply links to screenshots from presentation at each step]

[@rastko need a way to go backwards in config setup

[@rastko -- need example of cluster-based seed library]

[@rastko change gamma default to gamma 1]

[@rastko-- would remove everything NYI]

Running an analysis:
```
$XCPEDIR/xcpEngine -d ${MY_DESIGN} -m c
```

Example output:
```
/data/joy/BBL-extend/xcpWorkshop/output/rest_rciric/rest_rciric_201702150950/
```