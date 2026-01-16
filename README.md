# OOP-Bacillus-Strains
A mini project for microbiology strain characterization 
# Simple OOP example demonstrating OOP principles for microbiology strain research
# This models bacterial strains with attributes and behaviors relevant to your field

class Bacterium:
    # Static property (class attribute shared by all instances)
    species_count = 0  # Counts total species registered [web:7]

    def __init__(self, name, gram_positive=True):
        self._name = name  # Protected attribute (encapsulation)
        self._gram_positive = gram_positive  # Encapsulated attribute
        Bacterium.species_count += 1  # Update static counter

    # Encapsulation: Getter method for private-like attribute
    def get_name(self):
        return self._name

    # Static method: Doesn't need instance, utility for all bacteria
    @staticmethod
    def is_sporulating_firmicute(name):
        # Simple check for Firmicutes like Bacillus
        firmicutes = ["Bacillus", "Clostridium"]
        return any(family in name for family in firmicutes) [web:5]

    def sporulate(self):
        if self._gram_positive:
            return f"{self._name} forms spores in arid conditions."  # Behavior
        return f"{self._name} does not sporulate."

# Inheritance and Polymorphism
class Bacillus(Bacterium):
    def __init__(self, name, biocontrol_activity):
        super().__init__(name, gram_positive=True)
        self._biocontrol_activity = biocontrol_activity  # Subclass attribute

    # Polymorphism: Override parent method
    def sporulate(self):
        return f"Bacillus {self._name} produces endospores for biocontrol." [web:3]

# Usage example
strain1 = Bacterium("Escherichia coli", gram_positive=False)
strain2 = Bacillus("Bacillus thuringiensis", biocontrol_activity="nematicidal")

print(strain1.get_name())  # Encapsulation: Access via getter
print(strain1.sporulate())  # Polymorphism base
print(strain2.sporulate())  # Polymorphism override
print(Bacterium.species_count)  # Static property
print(Bacillus.is_sporulating_firmicute("Bacillus subtilis"))  # Static method [web:7]
