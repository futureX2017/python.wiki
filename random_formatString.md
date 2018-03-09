import random

captials = {'Alabama':'Montgomery', 'Alaska':'Juneau'}
file = open('quiz%s.txt' % (quizNum), 'w')

states = list(captials.keys())
random.shuffle(states)		#put the captials into random

correctAnswer = captials[states[num]]
wrongAnswers = list(captials.values())
del wrongAnswers[wrongAnswers.index(correctAnswer)]
wrongAnswers = random.sample(wrongAnswers, 3)
answerOptions = wrongAnswers + [correctAnswer]
random.shuffle(answerOptions)

quizFile.write('%s. What is the captial of %s?\n' % (qNum+1, states[qNum]))
quizFile.write(' %s. %s\n' % ('ABCD'[i], answerOptions[i]))

quizFile.close()



