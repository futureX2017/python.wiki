import os, shelve, pprint
import shutil

##########
#  OS         #
##########
os.path.join('usr','bin','spam')  			#'usr\\bin\\spam'
os.getcwd() 						#get current folder
os.chdir('c:\\Windows\\System32') 		#change work folder to the path
os.mkdirs('C:\\decilious\\walnut\\waffles') #create all the folders and subfolders
os.path.abspath('.') 					#return the absolute path of the current folder
os.path.isabs('.')					#False, judge if the path is an absolute path
								#os.path.isabs(os.path.abspath('.'))	#True
os.path.relpath('C:\\Windows', 'C:\\')	#Windows, return the relative path from the second parameter
path = 'c:\\Windows\\System32\\calc.exe'
os.path.basename(path)				# get the file name
os.path.dirname(path)				# get the path name
os.path.split(path)					#('C:\\Windows\\System32', 'calc.exe')	split and return the tuple of the path
'/usr/bin'.split(os.path.sep)			# ['','usr','bin']		split the path by the separator of the operating system
path.split(os,path.sep)				# ['C:','Windows','System32','calc.exe']
os.path.getsize(path)				# get the size of the file
os.listdir('C:\\Windows\\System32')		# list all the file of the folder
os.path.exists(path)					# check if the path is existing
os.path.isdir(path)					# check if the path is a directory
os.path.isfile(path)					# check if the path is a file

##########
#  FILE      #
##########
fileDir = 'C:\\Users\\your_home_folder\\hello.txt'
helloFile = open(fileDir)				# open a file by default mode 'r'
helloContent = helloFile.read()		# read all the contents into a string
helloContent = helloFile.readlines()		# read the whole file content into separate strings(array)
helloFile = open(fileDir, 'w')			# open a file by write mode, if the file is existing, recover all the contents
helloFile.write('Hello world!\n')		# write the content to the file, the '\n' won't add to every line if not specified
helloFile.close()					# close the file
helloFile = open(fileDir, 'a')			# open a file by write mode, if the file is existing, add all the contents to the end of the file
#mode 'w' and 'a', if the file specified was not existing, the file will be created.

##########
# SHELVE #
##########
shelfFile = shelve.open('mydata')		# open the shelf file, mydata.bak, mydata.dat, mydata.dir will be created automatically
cats = ['Zophie','Pooka','Simon']
shelfFile['cats'] = cats				# write the array cats into the file
list(shelfFile.keys())					# list all the keys from the shelf file
list(shelfFile.values())				# list all the values from the shelf file
shelfFile.cloase()					# close the file

##########
#  PPRINT #
##########
cats = [{'name':'Zophie', 'desc':'chubby'}, {'name':'Pooka','desc':'fluffy'}]
pprint.pformat(cats)
fileObj = open('myCats.py', 'w')
fileObj.write('cats = ' + pprint.pformat(cats) + '\n')		# write the dictionary into the py file
fileObj.close()
import myCats
myCats.cats						# get the dictionary from the module myCats
myCats.cats[0]
myCats.cats[0]['name']

##########
#  SHUTIL#
##########
shutil.copy('c:\\spam.txt', 'C:\\delicious')		# copy the file spam.txt to 'delicious' folder, and the new file name is the same to source file
shutil.copy('c:\\egg.txt', 'C:\\delicious\\egg2.txt')# copy the file egg.txt to 'delicious' folder, and the new file name is egg2.txt as specified
shutil.move('C:\\bacon.txt', 'C:\\eggs')		# move the bacon.txt file to eggs folder
									# Attention: if the eggs folder doesn't exist, the bacon.txt will be renamed to 'eggs'
shutil.move('C:\\bacon.txt', 'C:\\eggs\\new_bacon.txt')		# move the bacon.txt file to eggs folder and rename it to new_bacon.txt
												# Attention: if the eggs folder doesn't exist, exception will be thrown

####################
#  Delete file and folder  #
####################
os.unlink(path)					# if path is a file, the file will be deleted
os.rmdir(path)						# if path is a folder, and there is no sub folder and file in this folder, the folder will be deleted
shutil.retree(path)					# delete the whole folder even is has sub folders and files
filename.endswith('.txt')				# the string ends with '.txt'
import send2trash
send2trash.send2trash('bacon.txt')		# send the file to the Windows' trash box, the file can be recovered from the trash box
								# the disk will not be released by this command
								# there is no command to recover the file from trash box

#####################
#  Iterate the whole folder #
#####################
for folderName, subfolders, filenames in os.walk('c:\\delicious'):	# get all the subfolders and filenames from the specified folder
	for subfolder in subfolders:							# the walk() method has three return values
		print()f
	for filename in filenames:
		print()

##########
#  zipfile     #
##########
import zipfile

######## read ########
exampleZip = zipfile.ZipFile('example.zip')				# create a zipfile object
exampleZip.namelist()								# list all the folders and files in this zipfile
spamInfo = exampleZip.getinfo('spam.txt')				# get the file info
spamInfo.file_size									# the file size
spamInfo.compress_size								# the file size after compressing
round(spamInfo.file_size / spamInfo.compress_size, 2)		# calculate the fisrt parameter, and delete the third number after the dot
												# if the number is bigger than 4, add 1 to the second number, otherwise do nothing.
exampleZip.extractall()								# unzip the zipfile the the current work folder
exampleZip.extractall('C:\\delicious')					# unzip the zipfile the the specified folder
exampleZip.extract('spam.txt')							# unzip the specified from the zipfile to the current folder
exampleZip.extract('spam.txt', 'C:\\some\\new\\folders')		# unzip the specified from the zipfile to the specified folder
exampleZip.close()									# close the zipfile object
########## write #########
newZip = zipfile.ZipFile('new.zip', 'w')					# create a zipfile object with write mode
												# all the content existed in the new.zip will be covered
												# use 'a' mode to add new file to the existed zipfile
newZip.write('spam.txt', compress_type=zipfile.ZIP_DEFLATED)	# compress the spam.txt to new.zip with the algorithm deflate
newZip.close()


