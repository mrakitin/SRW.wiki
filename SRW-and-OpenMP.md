SRW and OpenMP
-
Sergey Yakubov implemented OpenMP support for SRW on Linux - https://github.com/SergeyYakubov/SRW/tree/openmp. I did minor updates to make it work on Windows as well. Here is the full list of changes - https://github.com/SergeyYakubov/SRW/compare/openmp...mrakitin:openmp_sergey?expand=1. Related ticket - https://github.com/mrakitin/SRW/issues/26.

Linux
-
On Linux it compiled great without any additional changes of the code. Recent gcc compilers [support OpenMP](http://stackoverflow.com/questions/1304363/how-to-check-the-version-of-openmp-on-linux#comment1150943_1304363) on Linux by default.

MS Windows
-
For Windows the code didn't compile since a Linux-specific function `gettimeofday()` for timing was used. I implemented a [cross-platform solution](https://github.com/SergeyYakubov/SRW/compare/openmp...mrakitin:openmp_sergey?expand=1#diff-10299e410e12b9267f34746c1307495bR1001) based on http://www.cplusplus.com/reference/ctime/clock/. Visual Studio solution files were updated to support OpenMP (`/openmp` flag) - https://msdn.microsoft.com/en-us/library/fw509c3b.aspx:
![VS_openmp_config](images/VS_openmp_config.png)

Mac OS
-
gcc compiler on Mac does not support OpenMP by default. I played a bit with it, but it didn't work, see [my comment](https://github.com/mrakitin/SRW/issues/26#issuecomment-275135598) for more details. Waiting help from RadiaSoft (https://github.com/mrakitin/SRW/issues/27).