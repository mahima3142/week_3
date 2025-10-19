# week_3
.def (design exchange format) file in 
```/Desktop/work/tools/openlane_working_dir/openlane/designs/picorv32a/runs/<recent_run>/results/floorplans less picorv32a.floorplan.def```
<img width="880" height="1282" alt="image" src="https://github.com/user-attachments/assets/bb655002-57e1-4e13-92de-1e798524671b" />
magic -T /Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs.tech/magic/sky130A.tech lef read ../../tmp/merged.lef def read picorv32a.floorplan.def
<img width="1364" height="910" alt="image" src="https://github.com/user-attachments/assets/b80351f0-3172-41b7-84b4-cbee56fa7bc8" />
#keys to use in magic
`s -> select v -> fit layout on screen left mouse, right mouse -> select z -> zoom arrow keys -> move layout`
<img width="2024" height="1202" alt="image" src="https://github.com/user-attachments/assets/933a9e9a-5926-4db3-8fe2-c02b2a5840c2" />
what in tcon window for information about selected cell
<img width="2240" height="1244" alt="image" src="https://github.com/user-attachments/assets/f387a653-85c1-4c74-9364-20424795d951" />
#Run placement
```/Desktop/work/tools/openlane_working dir/openlane/designs/picorv32a/runs/<recent_run>/results/placements/
`magic -T /home/vsduser/Desktop/work/tools/openlane_working_dir/pdks/sky130A/libs. tech/magic/sky130A.tech lef read ../../tmp/merged. lef def read picorv32a.placement.def```
