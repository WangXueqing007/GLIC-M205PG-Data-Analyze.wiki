## Dec 18th:
`https://stackoverflow.com/questions/6181935/how-do-you-create-different-variable-names-while-in-a-loop-python`
_Doesn't work...(dictionary)_

## Dec 20th:
* Methods to create subplots:
1. `fig, ((ax1,ax2,ax3,ax4),(ax5,ax6,ax7,ax8))= plt.subplots(figsize=(108,9),nrows=2,ncols=4)
#fig.subplots_adjust(bottom=0.025, left=0.025, top = 0.975, right=0.975)
fig.subplots_adjust(left=0.05, right=0.975, wspace=0.3, hspace=0.25)
#plt.suptitle ('Protein RMSD')
ax1.plot(frame_apo_m205p_CA,rmsd_apo_m205p_CA,'k')
ax1.set_xlabel('Time(ns)')
ax1.set_ylabel('RMSD(A)')
ax1.set_title('M205P apo C-alpha')`

2. `plt.subplot(221)
plt.plot(list_frame1,list_RMSD1)
#plt.fill_between (list_RMSD1+std1, list_RMSD1-std1, facecolor='b', alpha=0.3)
plt.xlabel('Time(ns)')
plt.ylabel('RMSD(A)')
plt.title('M205P apo')
plt.subplot(222)
plt.plot(list_frame2,list_RMSD2)
plt.xlabel('Time(ns)')
plt.ylabel('RMSD(A)')
plt.title('M205P holo')`

3. `ax1 = plt.subplot2grid((3, 3), (0, 0), colspan=3)
ax2 = plt.subplot2grid((3, 3), (1, 0), colspan=2)
ax3 = plt.subplot2grid((3, 3), (1, 2), rowspan=2)
ax4 = plt.subplot2grid((3, 3), (2, 0))
ax5 = plt.subplot2grid((3, 3), (2, 1))`

4. `plt.tight_layout()`
Subplot default:
`subplots_adjust(left=None, bottom=None, right=None, top=None,
                wspace=None, hspace=None)`
`left  = 0.125  # the left side of the subplots of the figure
right = 0.9    # the right side of the subplots of the figure
bottom = 0.1   # the bottom of the subplots of the figure
top = 0.9      # the top of the subplots of the figure
wspace = 0.2   # the amount of width reserved for blank space between subplots,
               # expressed as a fraction of the average axis width
hspace = 0.2   # the amount of height reserved for white space between subplots,
               # expressed as a fraction of the average axis height`

## Dec 21st:
Legend in subplots:
`ax1.plot(xtr, color='r', label='HHZ 1')
ax1.legend(loc="upper right")
ax2.plot(xtr, color='r', label='HHN')
ax2.legend(loc="upper right")
ax3.plot(xtr, color='r', label='HHE')
ax3.legend(loc="upper right")`