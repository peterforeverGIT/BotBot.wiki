```
!createbot @testy (+init) -> {!var rolllist \[\],!var idx 0}; testy1\s+(.+) -> !var rolllist ${eval(variables['rolllist'])+groups[1:2]}; testy2 -> ${variables['rolllist']}; testy3 -> {!var idx ${(eval(idx)+1)%(len(eval(variables['rolllist'])))}, ${eval(variables['rolllist'])[eval(idx)-1]}}; testy4\s+(.+) -> !var rolllist ${[x for x in eval(variables['rolllist']) if x != groups[1]]}
```