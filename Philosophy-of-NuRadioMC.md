# Philosophy of NuRadioMC
The Monte Carlo simulation of radio emission due to the Askaryan effect from in-ice particle showers that are induce by high energy neutrinos in the (Antarctic) ice and the subsequent detector simulation can be divided into four independent steps, the four _pillars of NuRadioMC_:
1. event generation
2. signal generation
3. signal propagation
4. detector simulation

_(The numbering follows the temporal structure of the physical processes. In a MC simulation the sequence will be different and not completely linear, e.g., we need to calculate the ray path before calling the signal generation module. And after we have the calculated the signal, we call the signal generation module again to calculate the signal attenuation along the path.)_

These four modules are complemented by a set of utility classes that can be accessed by all four modules such as 
* ice model (or in general the model of the medium, so that the simulation can also be used e.g. for Moon regolith)
* signal attenuation model
* ...

To assure maximum flexibility and ease of use of different codes and programming languages these four pillars are separated as much as possible. The modules can be written in any language but Python wrappers of the relevant functions are required (which can be achieved e.g. with http://cython.org/), so that the simulation can be steered from Python. 

To connect the modules to a end-to-end detector simulation, we define the following interfaces.

## interfaces between the four pillars
### disclaimer
the following interfaces are not yet the final decision and are likely to change with the development of NuRadioMC.
### event generation
the output of the event generation module is a list of events saved in a human readable ASCII file as defined in https://github.com/nu-radio/NuRadioMC/blob/master/data/NuRadioMCDummyEventList.txt

_downsides: so far this format does not allow to save meta parameters like the physics assumptions used so generate the events, the volume in which vertices are simulated and double bang events can't be specified_

### signal generation
All signal generation modules must provide a (Python) function with the following signature

    def get_frequency_spectrum(energy, theta, freqs, is_em_shower, n_index, R, model):
       """
    returns the complex amplitudes of the frequency spectrum of the neutrino radio signal

    Parameters
    ----------
    energy : float
        energy of the shower
    theta: float
        viewangle: angle between shower axis (neutrino direction) and the line
        of sight between interaction and detector
    freqs : array
        frequencies, the array must be equally spaced
    is_em_shower: bool
        true if EM shower, false otherwise
    n_index: float
        index of refraction at interaction vertex
    R: float
        distance from vetex to observer
    model: string
        specifies the signal model
        * ZHS1992: the original ZHS parametrization from E. Zas, F. Halzen, and T. Stanev, Phys. Rev. D 45, 362 (1992), doi:10.1103/PhysRevD.45.362, this parametrization does not contain any phase information
        * Alvarez2000: what is in shelfmc
        * Alvarez2011: parametrization based on ZHS from Jaime Alvarez-Muñiz, Andrés Romero-Wolf, and Enrique Zas Phys. Rev. D 84, 103003, doi:10.1103/PhysRevD.84.103003. The model is implemented in pyrex and here only a wrapper around the pyrex code is implemented

    Returns
    -------
    spectrum: array
        the complex amplitudes for the given frequencies

    """
### signal propagation
So far we focus on ray tracing solutions. Here, the interface is in form of a (Python) class:

    class ray_tracing:

    def __init__(self, x1, x2, medium, log_level=logging.WARNING):
        """
        class initilization

        Parameters
        ----------
        x1: 3dim np.array
            start point of the ray
        x2: 3dim np.array
            stop point of the ray
        """
that provides (at least) the following function:

    def has_solution(self):

    def get_number_of_solutions(self):

    def get_launch_vector(self, iS):
        """
        calculates the launch vector (in 3D) of solution iS

        Parameters
        ----------
        iS: int
            choose for which solution to compute the launch vector, counting
            starts at zero

        Returns
        -------
        launch_vector: 3dim np.array
            the launch vector
        """
    def get_receive_vector(self, iS):
        """
        calculates the receive vector (in 3D) of solution iS

        Parameters
        ----------
        iS: int
            choose for which solution to compute the launch vector, counting
            starts at zero

        Returns
        -------
        receive_vector: 3dim np.array
            the receive vector
        """
    def get_path_length(self, iS):
        """
        calculates the path length of solution iS

        Parameters
        ----------
        iS: int
            choose for which solution to compute the launch vector, counting
            starts at zero

        Returns
        -------
        distance: float
            distance from x1 to x2 along the ray path
        """
    def get_travel_time(self, iS):
        """
        calculates the travel time of solution iS

        Parameters
        ----------
        iS: int
            choose for which solution to compute the launch vector, counting
            starts at zero

        Returns
        -------
        time: float
            travel time
        """
    def get_attenuation(self, iS, frequency):
        """
        calculates the signal attenuation due to attenuation in the medium (ice)

        Parameters
        ----------
        iS: int
            choose for which solution to compute the launch vector, counting
            starts at zero

        frequency: array of floats
            the frequencies for which the attenuation is calculated

        Returns
        -------
        attenuation: array of floats
            the fraction of the signal that reaches the observer
            (only ice attenuation, 1/R signal falloff not considered here)
        """

### detector simulation
to be defined