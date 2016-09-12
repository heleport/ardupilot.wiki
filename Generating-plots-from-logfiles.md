* VPOZ.z is front/back (y)
* VPOZ.y is up/down (z)
* VPOZ.x is left/right (x)
* Innovations (compare estimated position to measured)
 * `mavgraph.py log13.bin VPKF.VIX VPKF.VIY VPKF.VIZ`
* Visual position
 * `mavgraph.py <log_file> VPOS.x VPOS.y VPOS.z`
* EKF evaluated position
 * `mavgraph.py <log_file> NKF1.PN NKF1.PE NKF1.PD`
* Latency from image capture time to receipt in pixhawk
 * `mavgraph.py <log_file> "VPOS.TimeUS/1000-VPOS.SampleUS"`
* Dumping to CSV
 * https://github.com/PX4/Firmware/tree/master/Tools/sdlog2
 * `mavlogdump.py log3.bin --format=csv --types VPOS > vpos.csv`
* Misc
 * Count unique values `pbpaste | sort | uniq | wc -l` 