If job submitted to the SGE scheduler runs long enough to fail after **exactly** 12 hours, you might want to revise the setting in `$SEYMOUR_HOME/analysis/etc/cluster/SGE/interactive.tmpl`. 

Change ``-h_rt=12:0:0`` to ``-h_rt=24:0:0`` or more.