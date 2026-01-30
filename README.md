<img width="3286" height="1080" alt="image" src="https://github.com/user-attachments/assets/a8f8b0c1-6042-41fe-9f81-d1cecc8f7bc5" /># Data-Science
Dimensionality Reduction Analysis

# Scree Plot
fig, ax1 = plt.subplots(figsize=(8, 5))
ax1.bar(range(1, 9), pca.explained_variance_, color='steelblue', alpha=0.7)
ax1.set_xlabel('Principal Component')
ax1.set_ylabel('Eigenvalue', color='steelblue')

ax2 = ax1.twinx()
ax2.plot(range(1, 9), np.cumsum(pca.explained_variance_ratio_) * 100, 'ro-')
ax2.axhline(y=80, color='gray', linestyle='--', alpha=0.7)
ax2.set_ylabel('Cumulative Variance %', color='red')
ax2.set_ylim([0, 105])

plt.title('Scree Plot')
plt.tight_layout()
plt.savefig('scree_plot.png', dpi=150)
plt.show()
