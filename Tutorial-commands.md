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


[@rastko there is nothing about modules here-- need details, or some explanation-- will lose absolutely everyone here otherwise]

[@rastko you really need screenshots of each step]


Running an analysis:
```
$XCPEDIR/xcpEngine -d ${MY_DESIGN} -m c
```

Example output:
```
/data/joy/BBL-extend/xcpWorkshop/output/rest_rciric/rest_rciric_201702150950/
```