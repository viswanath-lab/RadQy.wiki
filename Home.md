# Welcome to the MRQy wiki!
## Introduction
Quality control (QC) is a basic step in the analysis of Magnetic Resonance Imaging (MRI) data through a machine learning standard pipeline. Individual datasets usually have too many imaging scans obtained from different centers and using a variety of scanner equipment.  A key aspect of utilizing these cohorts for reliable model development and optimization of computational imaging tools is to curate datasets with minimal to no artifacts; implying they are relatively homogeneous in appearance [1]. 

Quantitative assessment of variations or artifacts known to exist in MRI data~\cite{schlett2016quantitative} can also provide \textit{a priori} cues regarding the generalizability of computational imaging models to unseen datasets, by helping identify:
\begin{packed_item}
\item \textit{Site- and scanner-specific variations} which cause poor reproducibility of machine learning models between cohorts and sites\cite{glocker2019machine, wachinger2019quantifying}. Beyond just differences in image acquisition parameters such as echo and repetition times, there may also be systematic occurrences of technical variations (e.g. voxel
resolution or fields-of-view) in subsets of a cohort i.e. \textit{batch effects}~\cite{leek2010tackling}. These are exemplified by distinctive variations in image and voxel dimensions both within as well as across 7 distinct sites within The Cancer Genome Atlas Glioblastoma Multiforme (TCGA-GBM) collection~\cite{tcia}; shown in Figure \ref{fig_fore_back}. 
\item \textit{Presence of imaging artifacts} which adversely affect the relative quality of clinical MR imaging scans within a cohort and significantly degrade model performance~\cite{zwanenburg2020image}. Issues such as magnetic field inhomogeneity, aliasing, motion, ringing, or noise~\cite{erasmus2004short,Bushberg} can cause individual datasets to deviate significantly from the remainder of the cohort; and need to be identified and corrected prior to analysis~\cite{um2019impact,schwier2019repeatability}.
\end{packed_item}






## References
[1] A. Basu, D. Warzel, A. Eftekhari, J. S. Kirby, J. Freymann, J. Knable, A. Sharma, and P. Jacobs, Call for Data Standardization:  Lessons Learned and Recommendations in an Imaging Study,  JCO Clinical Cancer Informatics, 1–11 (2019).


