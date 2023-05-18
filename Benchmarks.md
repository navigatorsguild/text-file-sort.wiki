The complexity of evaluating the performance of an external text file sort 

The performance of an external text file sort depends on multiple factors - number of lines, length of lines and available computational resources - CPU, memory, type of disk. Lines cannot be treated as records, and so when a line has to be moved to another location in the file we cannot just swap it with another line but have to move huge amounts of data. Another limiting factor is that the external sort contains at least two sequential parts - split work to concurrent tasks and merge the result. It is not obvious that the concurrent part is of benefit at all, as we have to merge all the data into the result file in the end.

# Design
The goal of this benchmark is to verify that there are minimal anomalies when increasing the file size of the file and that adding CPU resources improves the performance.
The basic unit work is a text line of approximately 50 bytes so the size of a file of 1 million lines is about 50 MB. We run the sort on files of increasing length and evaluate the growth in sort duration and the scalability to additional CPU.

# Analysis
## Small Files (5 - 100 MB)
![small-files](https://github.com/navigatorsguild/text-file-sort/assets/122003456/df334b1c-8f5b-4997-8eb1-a55b29d6fe77)

## Medium Files (50 - 1000 MB)
![medium-files](https://github.com/navigatorsguild/text-file-sort/assets/122003456/6a73cebb-80d6-4935-9fab-dc49decde490)

## Large Files (0.5 - 10 GB)
![large-files](https://github.com/navigatorsguild/text-file-sort/assets/122003456/cce3b27a-1557-4a2a-942b-36d2cfa0959e)



# Next Steps
